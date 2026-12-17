# Conditions, conversions and number ranges

## AND and OR evaluate everything

`AND` and `OR` always evaluate both sides. A check on the left does not protect an access on the right:

```
IF (Ptr <> 0) AND (Ptr^ > 10)       // Ptr^ is read also when Ptr = 0: the PLC stops
IF (Ptr <> 0) AND_THEN (Ptr^ > 10)  // the right side runs only when the left is TRUE
```

- Use `AND_THEN` and `OR_ELSE` when the right side must only run after the left one: pointer and reference access, array index,
  division, a comparison with a value that can be NaN.
- They work on BOOL only. For bit masks on WORD or DWORD keep `AND` and `OR`.
- The other way round: a call on the right side (a block call, a method with an effect) is skipped when the left side decides.
  When you change `AND` into `AND_THEN`, check that nothing on the right must run every cycle.

## Intermediate results

Arithmetic is done in the register width of the target (at least 32 bit, 64 bit on x64), not in the width of the operands.
So `(Count + 1) = 0` with `Count : WORD := 65535` is FALSE, while `TO_WORD(Count + 1) = 0` is TRUE. The result is only cut to
the target type when it is assigned. Consequences:

- When a wrap-around is intended, make it explicit with a conversion and a comment.
- When a wider result is needed, convert the operands before the operation; assigning the result to a wider variable afterwards
  is too late.
- The same expression can give different results on a 32-bit and a 64-bit target. Check the target when it matters.

## Conversions

- Converting to a smaller type cuts off silently. Check the range first and handle the out-of-range case as the requirement says,
  do not just clip.
- `REAL`/`LREAL` to an integer rounds. Use `TRUNC` when cutting off is meant. A value outside the integer range gives an
  undefined result on some targets.
- Floating-point values are rarely exactly equal: compare with a tolerance (risk rule).
- Integer division by 0 stops the PLC: check the divisor first, also when it is a parameter.

## Tests

TcUnit cases at 0, at the minimum and maximum of each type, just outside, and for each guarded access with the guard FALSE.
