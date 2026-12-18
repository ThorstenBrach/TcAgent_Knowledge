# Pragmas: conditional code and suppressed warnings

## Conditional compilation

`{IF <condition>} ... {ELSIF <condition>} ... {ELSE} ... {END_IF}` compiles only the first branch whose condition is true.
The other branches are not checked by the compiler at all.

| Condition | True when | Where it works |
|---|---|---|
| `defined(Name)` | `Name` is defined (`{define Name}`, or a compiler define of the project) | declaration and implementation |
| `hasvalue(Name, 'Value')` | the define has this value | declaration and implementation |
| `defined(variable: Var)`, `defined(type: Type)`, `defined(pou: Pou)` | the variable, type or POU exists | implementation only |
| `hasattribute(pou: Pou, 'attr')`, `hastype(variable: Var, TYPE)` | the attribute or type matches | implementation only |

Conditions combine with `NOT`, `AND`, `OR` and brackets.

- Defines set in the declaration or implementation of an object apply only in that object. Defines for the whole PLC project
  are compiler defines in the project properties (Compile); read them from the project (`tc_xml_get`, `tc_tree`) or ask the
  user before relying on one.
- Since build 4024 conditional pragmas also work in declarations (only `defined` and `hasvalue` there). They do not work in
  libraries.
- A branch that is not active is not compiled: `tc_check` and `tc_build` prove nothing about it. When you change code inside such
  a branch, say which define activates it and that it was not compiled, or ask the user whether to build that variant.
- Prefer a plain variable or a configuration value when the choice can be made at run time. Use conditional code only for what
  must differ at compile time (variants, targets, libraries that are not always there). For product variants check whether the
  project already uses variant management (`tc_variant`) before adding defines.

## Suppressed warnings

`{warning disable C0195}` ... `{warning restore C0195}` hides one compiler warning for the lines in between; placed in front
of a declaration it can hide it for a whole POU.

- Never add a `warning disable` without the user's OK. Fix the cause of the warning first: an explicit conversion, a removed
  unused variable, a corrected signature. A warning the agent hides is a finding the user no longer sees.
- When the user agrees, always close with `warning restore` for the same code, keep the range as small as possible, and write a
  comment that says why the warning is acceptable there.
- Existing `warning disable` pragmas are reported in a review when the reason is not written next to them.

## Message pragmas

`{info '...'}` and `{warning '...'}` print a message when the code is compiled; `{error '...'}` stops the build. They fit a
branch that must not be compiled in a variant (`{ELSE} {error 'Variant not supported'}`), not as reminders in normal code.
