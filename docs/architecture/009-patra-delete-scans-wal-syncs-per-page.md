# 009 — patra's `DELETE` and `UPDATE` scan the table, and a transaction syncs per page

**Status**: **constraints 1 and 2 are lifted at patra 1.17.1 (cyrius 6.7.19 and later; sit 1.13.5).** `DELETE` and `UPDATE` find their rows through the index for one `=`, a range, or an `OR` of `=`, and a page the transaction itself adds is not logged. What sit does about them, below, is still correct and is unchanged. Constraint 3 was not measured again. Kept, unrenumbered, as the record of why `index_stage` batches its deletes and `sit add` writes objects in BATCH mode.
**Applies to**: every write to `.sit/index.patra` (`index_stage`, `rewrite_index`, `rm`, `mv`), and any batch of writes in one patra transaction. Measured on the patra 1.16.6 fold (cyrius 6.7.18), 2026-10-30.

## The constraints

1. **A `WHERE` on an indexed column is a lookup for `SELECT` and a scan for `DELETE` and `UPDATE`.** `tbl_delete` walks every data page of the table and evaluates the condition on each row. The B-tree on the column is updated, but it is not used to find the rows. `entries(path)` has had an index since 1.4.6, and its comment says it makes `DELETE … WHERE path = ?` targeted. It does not.

   Measured over 4,000 rows already present, then one statement per row, in one transaction:

   | statement | 1,000 rows | 4,000 rows |
   |---|---:|---:|
   | `SELECT hash_hex … WHERE path = '…'` | 26 ms | 108 ms |
   | `DELETE … WHERE path = '…'` | 159 ms | 2,084 ms |
   | `UPDATE … SET hash_hex = '…' WHERE path = '…'` | 259 ms | 3,809 ms |

   So deleting one row per path is O(N²) over N paths: 4,000 new files spent 3.0 s of a 3.8 s `sit add` deleting rows that were not there.

2. **Inside a transaction, the WAL syncs once per distinct page the transaction touches.** Each before-image is written to the WAL and `fdatasync`ed before the page itself is written (`wal_log_page`), freshly allocated pages included. A table of `STR` columns stores 256 bytes per string, so 10,000 index rows fill about 1,660 pages, and one transaction that writes them makes about as many syncs: 3.6 s on this host's SSD (ext4) under load, where git's whole `git add .` takes 0.4–0.6 s.

3. **Rows deleted in bulk are reused only in part.** Clearing the table (`DELETE FROM entries`) and inserting it again grew a 10,000-row file from 7.9 MB to 15.9 MB over ten rounds, and each round was slower than the last (339 → 492 ms).

## How sit lives with them

- `index_stage` (1.13.0) reads the index once, then:
  - leaves alone a path already staged at the same id;
  - only inserts a new path;
  - deletes the rows that do go up to 24 in one statement, `OR`-joined. patra takes 32 conditions and 128 tokens per statement; 24 conditions use 99 tokens.
- Up to 24 paths, reading the whole index costs more than it saves: a one-file add went from 1.2 to 1.5 ms of CPU. So their rows are deleted in one statement and inserted again, without reading the index.
- The index is never cleared and rewritten wholesale: that is constraint 3.
- `sit add`'s objects are written in patra's BATCH mode, not in a transaction: that is constraint 2 ([ADR 0018](../adr/0018-object-writes-in-batches.md)). The index stays one transaction, so an add lands whole, and pays constraint 2 for it.

## At patra 1.17.3 (cyrius 6.7.24)

Both requests sit filed shipped in patra 1.17.1. The same table shape at both pins, 2026-12-20, one statement per row in one transaction:

| 4,000 rows | patra 1.16.6 | patra 1.17.3 |
|---|---:|---:|
| `DELETE … WHERE path = '…'`, on tmpfs | 2,163 ms | 177 ms |
| the same, first 1,000 / last 1,000 of them | 884 / 172 ms | 46 / 43 ms |
| `SELECT … WHERE path = '…'` | 126 ms | 45 ms |
| 10,000 `INSERT`s, on the SSD (ext4) | 3,516 ms | 178 ms |

A delete's cost no longer follows the size of the table. An existing page is still logged and synced once per transaction, so on the disk the 4,000 deletes took 1.7 s against 3.7 s, nearly all of it `fdatasync` on a shared host.
