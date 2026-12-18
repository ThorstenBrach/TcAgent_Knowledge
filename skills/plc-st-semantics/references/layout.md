# Memory layout of structures and blocks

## Padding is inserted, and it is not initialised

TwinCAT 3 aligns data to 8 bytes by default. A variable of up to 8 bytes starts at a multiple of its own size, so the compiler
inserts unused bytes (padding) between members and at the end of a structure. A function block also holds a hidden pointer to
its method table, 8 bytes on a 64-bit target, which can decide its alignment.

| Members, in this order | Size with the default alignment | Size with 1-byte packing |
|---|---|---|
| `LREAL`, `DINT`, `SINT` | 16 bytes | 13 bytes |
| `SINT`, `LREAL`, `DINT` | 24 bytes | 13 bytes |

What follows from it:
- `SIZEOF` of a structure is not the sum of its members. Never calculate a size or an offset by hand: use `SIZEOF`, and for an
  offset the address difference of two members.
- The padding bytes are not initialised. `MEMCMP`, a checksum or a hash over a whole structure can report a difference where
  every member is equal. Compare member by member, or clear the whole structure with `MEMSET` before it is filled and every
  time it is written as a whole.
- Ordering members from the largest to the smallest type keeps the padding small. Do not reorder the members of an existing
  structure that is exchanged, stored or persistent: its layout is part of a contract (see below).

## Data that leaves the PLC as a block of bytes

ADS clients, HMIs, other controllers, fieldbus process images, files and network telegrams see the bytes, not the members.
- Find out the layout the other side expects. If no document or tool shows it, ask the user.
- `{attribute 'pack_mode' := '1'}` on the line above the structure removes the padding (values 1, 2, 4 or 8 set the largest
  alignment). It is set per structure: check the layout of every structure used as a member as well, and set the attribute
  there too where the other side needs it.
- Changing a member, its type, its order or the packing of such a structure breaks the other side without any compiler
  error. Name every reader of the structure (`tc_find_references`, and ask about readers outside the project) before such a
  change.
- In an array of structures each element is padded at its end so the next one is aligned again: the element size is
  `SIZEOF(Element)`, not the sum of the members.

## Overlays

A `UNION` places all its members at the same address; its size is that of the largest member. It is the readable way to see
a `DWORD` as four bytes. The byte order is that of the target (little endian on x86 and x64); data from the network or a device
may use the other order - convert it explicitly and name the order in a comment. Do not use a `UNION` to convert between
numeric types: that is what the conversion functions are for.

## 32 and 64 bit

Pointers, `PVOID`, `XINT`, `UXINT` and `XWORD` have the width of the target (4 bytes on 32-bit, 8 on 64-bit). Any structure
that contains them, and every function block, changes its size and layout with the target. Do not exchange such a structure
with the outside, and do not store addresses as `UDINT` or `DWORD`: use `PVOID` or the pointer type. Check the target with
`tc_twincat_version` and the project's target platform when the code must run on both.

## Tests

TcUnit cases: `SIZEOF` of an exchanged structure against the size the other side expects; a comparison of two structures that
were filled member by member without clearing first.
