# References, pointers and VAR_IN_OUT

## Pick the kind of parameter first

| Need | Use | Watch out for |
|---|---|---|
| A value the block only reads | `VAR_INPUT` | It is a copy; a pointer or reference inside it still points to the original |
| An object the block must change, always given | `VAR_IN_OUT` | The caller must pass a variable on every call; no literal, no constant, no single bit |
| An object the block only reads, always given | `VAR_IN_OUT CONSTANT` | Accepts strings of any length and string literals |
| An object that may be missing or changes at run time | `REFERENCE TO` | Check `__ISVALIDREF` before every use |
| An address for an API or address arithmetic | `POINTER TO` | Check `<> 0`; nothing checks the size or the lifetime |

Prefer `VAR_IN_OUT` to a pointer when the object is always there. A pointer only because it was quicker to write is a finding
in a review.

## Binding and assigning are different

- `Target REF= Value` makes `Target` point to `Value`.
- `Target := Value` writes `Value` into whatever `Target` points to. With an unbound reference this stops the PLC.
- Copying one reference into another with `:=` copies the value, not the binding. Use `REF=` for the binding.
- At a call, `Block(Target := Value)` on a `REFERENCE TO` input binds it. This is the one place where `:=` binds.

## Valid is not the same as alive

`__ISVALIDREF` and `<> 0` only say that something was assigned. They do not say that the object still exists. Never keep the
address of a method or function local, of `VAR_TEMP`, or of a value returned by a property, beyond the call that made it:
the memory is reused in the next call.

## Methods and VAR_IN_OUT of the block

A method can be called before the body of its block ever ran. If the method uses a `VAR_IN_OUT` of the block, it reads through
an unbound reference (the compiler warns with C0371). Give the method its own parameter instead, or check the binding first.

## After an online change

A change that moves data in memory can leave pointers and references pointing to the old place.
- Since TwinCAT 3.1.4026 the runtime can move pointers and references to symbol-known PLC data along with it; a PLC project
  setting controls this. Find the build with `tc_twincat_version` and the setting in the project, or ask the user.
- On older builds, for memory outside the PLC, or when unsure: set the pointer or reference again every cycle from a known static
  object (`Target REF= Source;` at the start of the body), or check it before each use.
- Do not remove such a refresh because the target is new: the setting may be off.

## Review checks

- Every `REFERENCE TO` checked with `__ISVALIDREF`, every pointer and interface with `<> 0`, before use, with `AND_THEN`.
- No address of a temporary stored in a member, returned, or passed to an asynchronous block.
- No `REF=` and `:=` mixed up (look for `:=` on a reference where a new target is meant).
- Pointers that must survive an online change are refreshed or the build and setting are confirmed.
