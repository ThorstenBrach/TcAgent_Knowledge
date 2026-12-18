# FB_init, FB_reinit, FB_exit and state that must last

## State in methods does not last

Variables in the `VAR` of a method start again at every call. A `TON` or `R_TRIG` there never sees the previous call: the timer
never runs out, the edge fires every time. Keep such state in the block (its `VAR`), or in the method's `VAR_INST`.

## When the lifecycle methods run

| Event | What runs |
|---|---|
| Download (new instances) | `FB_init` with `bInCopyCode = FALSE`; `bInitRetains` says whether retain data starts from its initial values |
| Restart without a new download | `FB_init` with `bInitRetains = FALSE`, `bInCopyCode = FALSE` |
| Online change that only changes code | nothing - the instance stays as it is |
| Online change that changes the instance (variables added, removed, retyped) | old `FB_exit(bInCopyCode := TRUE)`, new `FB_init(bInitRetains := FALSE, bInCopyCode := TRUE)`, then the old values are copied into the new instance, then `FB_reinit` |
| Instance removed or PLC stopped for good | `FB_exit(bInCopyCode := FALSE)` |

What follows from it:
- Values that `FB_init` sets can be overwritten by the copy in an online change. Work that must happen after the copy belongs in
  `FB_reinit`.
- `FB_exit` with `bInCopyCode = TRUE` is not the end of the object: do not release a handle or memory there that the copy hands
  to the new instance. Decide per resource: hand it over, or release it and get a new one in `FB_reinit`.
- Values from the instance declaration (`Block : SomeFB := (Speed := 10);`) are set after `FB_init` ran. To have a value in
  `FB_init`, give `FB_init` an extra input and pass it as `Block : SomeFB(10);`.

## Rules

- Keep the signature: `FB_init` has `bInitRetains` and `bInCopyCode`, and returns BOOL. The return value is ignored, so report a
  failed initialisation through the block's own status output.
- Never call `FB_init` yourself to reset a block: it initialises everything again, nested blocks too. Write a `Reset` method
  that resets what the requirement asks for.
- With `EXTENDS`: `FB_init` of the base runs first and `FB_exit` of the base runs last, both by themselves. `FB_reinit` of the
  base does not: call `SUPER^.FB_reinit()` when the base needs it.
- Many lifecycle details changed between builds (pointer moving since 4026, related project settings). Check the build with
  `tc_twincat_version` before relying on one.

## Attributes for initialisation and online change

Read them where they are used, and add one only when the requirement needs it:

| Attribute | Where | Effect |
|---|---|---|
| `{attribute 'call_after_init'}` | above the block and above one of its methods | That method runs after `FB_init` and after the values of the instance declaration were set, before the tasks start. The method has no `VAR_INPUT`. A block that extends such a block needs the attribute too; override the method and call `SUPER^` |
| `{attribute 'init_on_onlchange'}` | above a variable or a block instance | Starts it again from its initial value at every online change. Not after a fast online change (code-only change), unless the project switches fast online change off |
| `{attribute 'no_copy'}` | above a variable | The value is not copied into the moved instance at an online change, but initialised: for a pointer that would keep the old address |

- `call_after_init` is the place for work that needs the values of the instance declaration, which `FB_init` does not see yet.
- `init_on_onlchange` and `no_copy` lose a value at every online change: ask whether that is wanted, and say so in a comment.
- Breakpoints in a `call_after_init` method may not stop as expected; test it with a TcUnit test or a value read afterwards.

## Proof

A build does not run any lifecycle method. Name the events of the table that the change touches and how each was checked;
an online change of a changed instance can usually only be checked on a test system.
