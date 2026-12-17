# Data shared between tasks

## Find out who writes and who reads

1. For each shared variable: `tc_find_references` (access kind read/write) and, for each place, which task runs it
   (`tc_task action=list`, and who calls the program or instance). Methods, properties and global instances count too.
2. Name the unit that must stay consistent: one value, a read-modify-write (`Count := Count + 1`), or several fields that belong
   together (position and its time stamp).
3. Done when each variable has a list of writer tasks and reader tasks.

One writer and one reader of a single elementary value: usually no lock. Everything else needs one of the mechanisms below,
on one core as well as on several: a faster task can interrupt a slower one in the middle of an update.

## Mechanisms

| Mechanism | Fits when | Rules |
|---|---|---|
| `TestAndSet` on a shared flag | the caller can try again next cycle | Returns TRUE only when this caller got the flag; on FALSE do not touch the data and do not clear the flag. Never wait for it in a `WHILE` loop |
| `FB_IecCriticalSection` | very short sections, a short wait is acceptable | `Enter` can block the task; check its result; `Leave` on every path |
| One writer, a copy for the readers | data flows one way | The writer fills a buffer, then switches an index or flag; readers copy the whole record; needs a defined handshake, a flag alone is not enough |

Both blocks are in Tc2_System. Check their interface in this project with `tc_lib_signatures` before writing the call.

- Every task uses the same flag or lock object for the same data. A lock per task protects nothing.
- Copy under the lock, release, then work with the copy. Never hold a lock over cycles, file or network calls, or waits.
- Several locks: always take them in the same order in every task.
- Release only what this caller took, also after an early `RETURN`.

## Blocks that talk to ADS

An instance of a block that uses ADS (file, ADS read/write, many library blocks) must always be called from the same task.
Called from another task it fails with ADS error 0x709 (1801, invalid context); a lock does not help. Give the block one owner
task and exchange plain request and result data with the other tasks.

## Cycle time

Check the cycle time and the real execution time of the fast task (`tc_task`, `tc_realtime`) before adding copies or locks to
it. Heavy loops and string work belong in a slow task.

## Proof

A build and a test run prove nothing about races: they depend on timing. Report the writer/reader list, the mechanism chosen
and why, and that concurrency was checked by reading the code.
