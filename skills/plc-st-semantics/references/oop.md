# Interfaces, inheritance and properties

## Choose the simplest form

A function for a calculation, a function block for something with state, a method for an operation on that state, an interface
when several blocks must be exchangeable. Reuse by composition (a block holds another) before inheritance. Do not add
inheritance to code that does not need it as part of another change.

## Rules of the language

- A block `EXTENDS` one base and `IMPLEMENTS` any number of interfaces.
- There is no overloading: a method with the name of a base method must have exactly its signature (inputs, outputs, return
  type, access). A different parameter list is a compiler error, not a second variant.
- A changed interface must be changed in every block that implements it: find them with `tc_find_references`. For a new block,
  `tc_plc_create kind=function_block implements=<Interface>` creates all methods and properties as stubs.
- `ABSTRACT` exists since TwinCAT 3.1.4024; check the build (`tc_twincat_version`) before using it.
- An interface variable is checked with `<> 0` before a call (not with `__ISVALIDREF`). Use `__QUERYINTERFACE` to ask a block for
  another interface, never a pointer cast.

## Sizes fixed per instance

Since TwinCAT 3.1.4026 a block can declare `VAR_GENERIC CONSTANT` with an integer constant, for example `MaxCount : UDINT := 1;`.
Each instance sets it in angle brackets: `Buffer : BufferFB<100>;`, an expression in round brackets: `BufferFB<(2 * Size)>`.
Inside the block it sizes arrays and strings like any constant.

- Use it instead of `__NEW` or a pointer when the size differs per instance but is known when the code is written.
- In the declaration the generic constants come before `EXTENDS` and `IMPLEMENTS`; a derived block can fix the value of the
  base (`EXTENDS BufferFB<100>`) or pass its own on.
- The initial value only serves the compile check of the block itself.
- A change to a block with `VAR_GENERIC CONSTANT` cannot be loaded by online change: it needs a download. Tell the user before
  using it in code that is changed on a running machine.
- Check the build (`tc_twincat_version`) first; older builds do not know it.

## Assigning a block copies it

`BlockB := BlockA` copies all of A's variables into B, also internal pointers, handles and timers. B is not a second object that
shares A; it is a copy of its state at that moment, with addresses that point into A. To share an object, pass a reference or an
interface. To forbid copies, a block can carry `{attribute 'no_assign'}`.

## Properties run code

- Reading a property runs its Get method. A getter with an effect (counting, starting something, a slow calculation) runs on
  every read, and with `{attribute 'monitoring' := 'call'}` also every time the value is shown online.
- Read such a property once into a local variable when the value must be the same in several places of one cycle.
- A property that is only read has no Set. A Set that ignores the value is a trap.
- A getter that returns a reference returns one to a living object, never to a local of the getter.

## Methods are not the body

Calling a method does not run the body of the block. Timers, edges and asynchronous blocks in the body still need the body to be
called every cycle.
