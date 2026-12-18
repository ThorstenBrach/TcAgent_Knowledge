# Exceptions: __TRY, __CATCH, __FINALLY

## Prevent first

A division by zero, an array index outside the bounds or an invalid pointer stops the PLC. The first answer is a check before
the access (`expressions.md`, `strings-arrays.md`, `references.md`). Exception handling is the second line, for code that
cannot check every input beforehand, and it does not replace those checks.

## Availability

`__TRY ... __CATCH(Exc) ... __FINALLY ... __ENDTRY` exists from TwinCAT 3.1 build 4024 on 32-bit runtimes and from build 4026 on
64-bit runtimes. Check the build with `tc_twincat_version` and the target platform of the project before writing it; on an
older build the code does not compile, and the user must decide what to do instead.

## How it runs

- An exception in the `__TRY` part skips the rest of it and runs `__CATCH`. `Exc` is of type `__SYSTEM.ExceptionCode`; after the
  `__CATCH` part it is back to `RTSEXCPT_NOEXCEPTION`, so copy it there if it is needed later.
- `__FINALLY` runs in both cases, after `__CATCH` when there was an exception.
- An exception inside `__CATCH` or `__FINALLY` is not caught by that block. With nested blocks the outermost one gets it.
- `F_RaiseException` outside a `__TRY` stops the PLC like any other exception.
- On x86 targets an exception of a floating-point operation can leave the runtime in a state it does not recover from. Do
  not rely on catching floating-point errors there: check the operands, or use the implicit check functions the documentation
  names for this case (`tc_docs`).

## Rules

- Catching is not handling. In `__CATCH` set a defined state: a status or error output of the block, a safe output value, a
  message for the operator or the log. Never continue silently with a half-written result.
- Keep the `__TRY` part small, around the operation that can fail, so it is clear what was skipped.
- No exception handling to hide a known bug: fix the cause (`plc-debugging`).
- Ask the user whether the machine may go on after the exception at all. A caught exception in a machine function is still a
  fault.

## Proof

A TcUnit test can trigger the exception with the input that causes it (division by a zero parameter, an index out of range) and
check the state the block reports afterwards. Name the build and platform the test ran on.
