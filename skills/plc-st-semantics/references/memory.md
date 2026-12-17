# __NEW, __DELETE and dynamic memory

## Ask first whether it is needed

A fixed array with a known upper size is simpler, faster and cannot fail at run time. Use dynamic memory only when the size is
really unknown until run time, and only after the user agreed to the extra risk.

Dynamic memory comes from the router memory of TwinCAT. An allocation takes time, can fail when no large enough free block is
left (also when enough memory is free in total), and fragments the memory over time. Allocate in a start or reconfiguration
phase, never every cycle.

## Rules for __NEW and __DELETE

- `Ptr := __NEW(SomeType)` returns 0 when it fails. Check it before any use and report the failure through the block's status.
- An own function block or structure created with `__NEW` needs `{attribute 'enable_dynamic_creation'}` on its declaration.
- Keep the pointer you got from `__NEW` unchanged; walk through the memory with an index or a second pointer.
- One owner frees it with `__DELETE`. `__DELETE` sets only that variable to 0; every copy of the address elsewhere is now
  invalid and still not 0. Do not hand out copies that outlive the owner.
- `__DELETE` of a block runs its `FB_exit`. Delete through a pointer of the exact type that was created, not through a base
  type or an interface, or the cleanup of the derived block can be skipped.
- Never `__DELETE` memory that was not created with `__NEW`.
- An asynchronous block that got the address of the memory may still write to it: free it only after that block finished.

## Online change

An online change cannot change the layout of a type that is created dynamically: such a change needs a download. In
`FB_exit(bInCopyCode := TRUE)` do not free memory that the new instance takes over (see `lifecycle.md`).

## Library buffers

If the project uses a dynamic-memory library (for example Tc3_DynamicMemory), use it instead of raw `__NEW`. A resize can move
the buffer: read the address again after every resize. Check the interface with `tc_lib_signatures`.

## Proof

A build cannot show leaks or fragmentation. Name where memory is created and freed, the failure path, and that memory use on the
target should be watched over time (risk rule on memory monitoring).
