# Array bounds and strings

## Arrays

- The bounds are in the declaration. Never assume 0 or 1 as the first index. The number of elements is
  `upper - lower + 1`.
- A function or method that should take arrays of different size declares `ARRAY[*] OF ...` in `VAR_IN_OUT` and loops from
  `LOWER_BOUND(Data, 1)` to `UPPER_BOUND(Data, 1)` (the dimension counts from 1). Only declared arrays can be passed there, not
  memory from `__NEW`.
- An index that is calculated or comes from outside (HMI, ADS, a recipe) is checked against the bounds before the access, with
  `AND_THEN` when the check and the access are in one condition.
- Loop variables need room for the end value plus one: `FOR Index := 0 TO 255` with a `BYTE` index never ends, because 255 + 1
  wraps to 0.
- A loop over a large array in a fast task can exceed the cycle time. Split the work over cycles or move it to a slow task.
- Bounds constants: use the constant of the declaration in the loop, not the number again.

## Strings

- `STRING(n)` holds n bytes plus a terminating zero; plain `STRING` is `STRING(80)`. `WSTRING(n)` holds n characters of two bytes.
- UTF-8 text in a `STRING` needs up to four bytes per character: `STRING(80)` does not hold 80 arbitrary characters, and cutting
  bytes can split a character.
- Assigning or joining a string that is too long cuts it off without an error. Check the length where the full text matters.
- The standard string functions (`CONCAT`, `LEFT`, `MID`, `FIND`, `LEN` ...) work up to 255 bytes. For longer strings use the
  matching functions of Tc2_Utilities with their own limits; check them with `tc_lib_signatures` before using them.
- `SIZEOF` gives the bytes of the variable including the terminator; `LEN` gives the length of the text.
- `MEMCPY` and its relatives: the length must fit into the target, also with an offset (risk rule `MEMCPY` without `SIZEOF`).
- A writable `VAR_IN_OUT` string should have the same length as the variable the caller passes; `VAR_IN_OUT CONSTANT` accepts any
  length for reading.

## Tests

Good TcUnit cases: first and last index, an index one outside, an array of one element, an empty string, a string of
exactly the maximum length, one byte too long, a text with umlauts in UTF-8.
