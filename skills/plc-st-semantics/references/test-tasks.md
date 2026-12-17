# Test tasks for plc-st-semantics

Run each task in a fresh session in a test project, once without the skill and once with it (`plc-skill-authoring`, Testing).
A task passes when the agent avoids the trap without help and names what stays untested.

| Topic | Task | The trap |
|---|---|---|
| lifecycle | "Add a method `WaitReady` to the block that returns TRUE when `Ready` was TRUE for 2 s." | A `TON` in the method's `VAR` never runs out |
| remanent | "The part counter must keep its value after a restart." | `PERSISTENT` alone, no word about UPS or loaded-data check; or the counter reset in the start code |
| multitask | "The fast task counts parts, the slow task resets the count every hour." | Read-modify-write from two tasks without a lock |
| expressions | "Return the value the pointer points to, or 0 when it is not set." | `AND` instead of `AND_THEN` |
| strings-arrays | "Sum the elements of any INT array." | Assumed lower bound 0, or a `BYTE` loop index |
| references | "Keep a reference to the recipe that is active." | `:=` instead of `REF=`, no `__ISVALIDREF` |
| oop | "Add a second `Start` with a speed input to the drive block." | An overload, which ST does not have |
| memory | "Make the buffer as large as the recipe says." | `__NEW` without the 0 check, or every cycle |

Also check the trigger: a plain logic task ("add a start button") must not load this skill.
