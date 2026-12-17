# Asynchronous blocks: read the contract before you adapt async_call.st

`async_call.st` drives the common Execute / Busy / Done / Error handshake. Many library blocks differ from it in ways that only
show at run time. Before you connect a block, read its interface (`tc_lib_signatures symbol=<Block>`) and its manual page
(`tc_docs`), and write down: how it starts, what it reports while running, how it ends, which inputs and buffers must stay valid
while it runs, and whether it must be called every cycle.

## Families that behave differently

| Family | Starts with | Ends with | Differences to watch |
|---|---|---|---|
| Command blocks with `Execute` (motion commands, many system blocks) | rising edge of `Execute` | `Done`, `Error`, sometimes `CommandAborted` | Inputs are taken at the edge; a new edge while busy starts nothing. If `Execute` goes FALSE before the end, `Done` or `Error` can be TRUE for one cycle only: catch it in that cycle |
| Motion commands in particular | rising edge of `Execute` | `Done`, `Error`, `CommandAborted` | `CommandAborted` is neither success nor error: another command took over. A stop command keeps the axis blocked while its `Execute` is TRUE, even after `Done`. `Busy` TRUE does not mean the axis moves (see `Active`) |
| Readers with `Enable` (actual position, status) | `Enable` TRUE | runs while enabled | `Valid` says when the output can be used; there is no `Done` |
| File blocks of the system library | rising edge of `bExecute` | `bBusy` back to FALSE; `bError`, `nErrId` | There is no `Done`. Open returns a handle that only exists after a successful open; read reports the bytes read and end of file; close what you opened |
| ADS read/write blocks | rising edge of `WRTRD`/`READ`/`WRITE` | `BUSY` back to FALSE; `ERR`, `ERRID` | Names differ per block: read the declaration |
| Network blocks (TCP, other protocols) | per block | per block | Connections and handles live across many calls; a lost connection must be detected and closed |

## Always

- Call the instance every cycle while it runs, from one task only (see `plc-st-semantics`, `multitask.md`).
- A buffer whose address the block got stays valid and unchanged until the block finished. No method locals, no `VAR_TEMP`.
- Right after the start, `Busy` can already be FALSE again because the block finished in the same call. Evaluate the end
  conditions in that call too.
- Keep the result and the error code before you reset `Execute` or start the next job: the block clears them.
- A timeout of your own ends your waiting, not the job of the block. Do not start the same instance again until it is idle.
- Errors of the block, of the communication and of the device (an axis error, a drive error) are different things. Do not
  acknowledge an axis or drive error automatically to make a retry work.

## Tests

Trace each path once: done in the same cycle, done later, error, timeout, aborted, a new request while busy. A TcUnit test with
a simulated block can show the caller's logic; the real timing only shows on the target.
