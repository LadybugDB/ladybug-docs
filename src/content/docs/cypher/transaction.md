---
title: Transactions
description: "ACID-compliant transaction management with atomic, durable, and serializable operations"
---

Ladybug implements a transaction management subsystem that is atomic, durable and supports serializability.
Satisfying these properties makes Ladybug ACID-compliant, as per database terminology.

Every query, data manipulation command, DDL (i.e., new node/rel table schema definitions), or `COPY FROM` command to Ladybug is part of a transaction. Therefore, they exhibit all-or-nothing behavior. After one or more of these commands are executed and committed successfully, you are guaranteed that all changes will persist in their entirety. If the commands do not execute successfully or are rolled back, you are guaranteed that none of the changes will persist. `COPY FROM` is an exception in two cases, because it is made durable by a checkpoint rather than by the write-ahead log (WAL): when automatic checkpoints are turned off, and when that checkpoint fails. See [`COPY FROM` and large indexes](#copy-from-and-large-indexes).

Apart from those `COPY FROM` cases, these conditions hold even if your system crashes at any point during a transaction. That is, once you commit a transaction successfully, all your changes will persist even if there is an error *after* committing. Similarly, if your system crashes before committing or rolling back, then none of your updates will persist.

:::danger[Important properties of transactions]
- Each transaction is identified as a read or write transaction (see below for how this is done)
- By default, several read and write transactions can run at the same time. If two write transactions update or delete the same row, or insert the same primary key, the one that hits the conflict fails with an error and is rolled back (see [Concurrent write transactions](#concurrent-write-transactions))
- There are two ways to use transactions: (i) manually beginning and committing/rolling back transactions;
or (ii) auto-committing (see below for more details on both)
:::

## Manual Transaction

### Transaction Statement

Ladybug supports the following transaction statements.

- `BEGIN TRANSACTION`: starts a read-write transaction.
- `BEGIN TRANSACTION READ ONLY`: starts a read-only transaction.
- `COMMIT`: commit changes in current transaction.
- `ROLLBACK`: rollback changes in current transaction.

### Manual transaction
```cypher
BEGIN TRANSACTION;
CREATE (a:User {name: 'Alice', age: 72});
MATCH (a:User) RETURN *;
COMMIT;
```
The above statements start a manual read-write transaction, add a new node, and within the same transaction also read all of the tuples in the User table. Finally, the transaction is committed. If you replace `COMMIT` with `ROLLBACK`, the added `('Alice', 72)` node record will not persist in the database.

If any statement in a manual transaction fails, the whole transaction is rolled back, including the statements that already succeeded. The connection then has no open transaction, so a following `COMMIT` fails with `No active transaction for COMMIT.` One exception: if `COMMIT` fails because the checkpoint that `COPY FROM` or a large `CREATE ART INDEX` runs at commit failed, the transaction is already committed and is not rolled back (see [`COPY FROM` and large indexes](#copy-from-and-large-indexes)).

You can also start a read-only transaction with `BEGIN TRANSACTION READ ONLY`. Read-only transactions are not allowed to write to the database. You would typically start one to run several read queries against the same snapshot of the database: it doesn't see changes that other transactions commit after it began. Unlike a read-write transaction, an open read-only transaction does not make `CHECKPOINT` or another connection's `COPY FROM` wait.

### Auto transaction
If you send a command without manually beginning a transaction, it will automatically be wrapped around a transaction. For example, the following query will be automatically wrapped around a transaction that will be executed in a serializable manner.

```cypher
CREATE (a:User {name: 'Alice', age: 72});
```

## Concurrent write transactions
By default, several write transactions can be open at the same time. Transactions that write different rows don't conflict. Two write transactions conflict when they update or delete the same row, or insert the same primary key value:
- The update that runs second fails at once, with `Write-write conflict of updating the same row.`
- The delete that runs second fails at once, with `Write-write conflict: deleting a row that is already deleted by another transaction.`
- Both inserts are accepted, and the transaction that reaches `COMMIT` second fails, with `Found duplicated primary key value ..., which violates the uniqueness constraint of the primary key column.`

The transaction that hits the error is rolled back; the other one can commit. A schema change (`ALTER`, `DROP`) can also conflict with another transaction writing to the same table.

To allow only one write transaction at a time, set `enable_multi_writes` to false, either when opening the database (for example `Database(path, enable_multi_writes=False)` in Python) or with:

```cypher
CALL enable_multi_writes=false;
```

A second write transaction then fails to start while one is open, with `Cannot start a new write transaction in the system. Only one write transaction at a time is allowed in the system.`

## Checkpoint
The `CHECKPOINT` statement merges the changes in the WAL into the database file.

```cypher
CHECKPOINT;
```

`CHECKPOINT` interacts with other transactions as follows:

- It waits about 5 seconds for open write transactions to finish. If one is still open, it fails with `Timeout waiting for active write transactions to leave the system before checkpointing. If you have an open write transaction, please close it and try again.`
- While it waits and while it runs, new write transactions wait to start. Reads continue.
- Open read-only transactions don't block it and keep reading the snapshot they began with. The WAL file is then kept until a later checkpoint that runs after they have finished.
- Inside a manual transaction, `CHECKPOINT` fails with `Found active transaction for CHECKPOINT.`, and the transaction is rolled back.
- An on-disk database opened read-only refuses `CHECKPOINT`. An in-memory database has nothing to write, so `CHECKPOINT` succeeds without effect on disk.

### Automatic checkpoint
By default, a checkpoint also runs automatically when a write transaction commits and the WAL has grown beyond the checkpoint threshold (16 MB by default; see [Configuration](/cypher/configuration)). To change the threshold, or to turn automatic checkpoints off:

```cypher
CALL checkpoint_threshold=16777216;
CALL auto_checkpoint=false;
```

An automatic checkpoint differs from `CHECKPOINT` in two ways:
- If other write transactions are open, the commit doesn't wait for them and leaves the checkpoint to a later commit. Once the checkpoint has been put off for 30 seconds, or the WAL has grown by another threshold's worth (to 32 MB with the default), a commit waits about 5 seconds for the open writers.
- If an automatic checkpoint fails or times out waiting, the commit still succeeds, because it is already durable in the WAL. A warning is printed to standard error, and a later commit tries again. If the warning says the database refuses further writes, reopen the database.

### `COPY FROM` and large indexes
`COPY FROM` doesn't write its rows to the WAL. Instead, its commit first waits for the other write transactions to finish, and then runs a checkpoint. New write transactions wait until it is done.

The wait fails, and the transaction is rolled back, if:
- another write transaction is still open after about 5 seconds, or
- another transaction that checkpoints at commit is already committing (the commit then fails at once).

For an auto-committed `COPY FROM`, the statement itself fails. Run it again once the other transactions finish.

If the checkpoint itself fails (for example, on a disk error), the commit reports an error even though the transaction committed. The new rows are in the database for now, but not in the WAL. Don't run the `COPY FROM` again, since the rows are already there. Instead:
- If the error says the database refuses further writes, reopen the database and check whether the rows are present. They survive only if the checkpoint got far enough to be finished on reopen.
- Otherwise, run `CHECKPOINT`. The rows are lost on restart unless a checkpoint succeeds.

:::caution[`COPY FROM` with `auto_checkpoint` off]
With `auto_checkpoint` off, `COPY FROM` skips that checkpoint, and its rows are still not in the WAL. They become durable only at the next checkpoint. Closing the database normally runs one by default, but a checkpoint on close that fails is not reported, so run `CHECKPOINT` yourself after the load. If the process crashes or exits without closing the database first, the copied rows are lost, even though `COPY FROM` reported success.
:::

A `CREATE ART INDEX` whose index is larger than 256 MB also checkpoints as part of its commit, whatever `auto_checkpoint` says, and waits for other write transactions the same way. If that checkpoint fails, the index is not lost: reopening the database rebuilds it from the table. Creating a full-text or vector index (`CREATE_FTS_INDEX`, `CREATE_VECTOR_INDEX`) also checkpoints as part of its commit and waits the same way.

## Recovery
When an on-disk database is opened, Ladybug replays the WAL left by an earlier crash, so every committed transaction is restored and nothing from an uncommitted one is.

Two options you pass when opening the database affect recovery: `throw_on_wal_replay_failure` and `enable_checksums`, for example `Database(path, enable_checksums=False)` in Python.

A crash or power loss can cut the WAL off in the middle of a record, or leave its last record damaged. By default (`throw_on_wal_replay_failure` false), opening the database drops such a damaged end of the WAL and keeps the commits before it. With the option true, any problem replaying the WAL fails the open.

Starting in v0.24.0, the default drops only damage that looks like the end of an interrupted write. If intact records follow a damaged one, or a record is intact but cannot be replayed (for example, one written by a newer version), the open fails and the WAL file (`<database>.wal`) is left untouched. The error message then says one of two things:
- A size to truncate the WAL to. Truncating opens the database without any transaction from that point on. Copy the database and WAL files first.
- Not to truncate, because a checkpoint follows the damage and truncating could apply transactions twice.

:::note[Changed in v0.24.0]
Up to v0.23.1, the default dropped everything from the first record that could not be replayed, including intact commits after it.
:::

This check is best-effort and cannot recognize every kind of damage. A read error or running out of memory during replay also fails the open and keeps the WAL.

A read-only open fails with `Cannot open database in read-only mode while checkpoint recovery is pending` when the last checkpoint was interrupted, or when it ran while a read-only transaction was open and no later checkpoint has finished (closing the database normally runs one by default). As the error says, if another process is checkpointing, retry after it finishes; otherwise open the database read-write once to complete recovery, then reopen it read-only.

Opening a database with a different `enable_checksums` setting from the one that wrote its WAL fails and keeps the WAL, whatever `throw_on_wal_replay_failure` says. (The error spells the option `enableChecksums`.) To change the setting:

1. Open the database with the original setting.
2. Run `CHECKPOINT`.
3. Reopen it with the new setting.

The error message suggests export and import, but the checkpoint is enough.
