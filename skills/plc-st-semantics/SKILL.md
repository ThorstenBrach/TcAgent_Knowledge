---
name: plc-st-semantics
description: How TwinCAT ST and the PLC runtime really behave where code that compiles still fails on the machine - references and pointers, FB_init/FB_exit and online change, RETAIN/PERSISTENT, data shared between tasks, __NEW/__DELETE, string and array limits, short-circuit and number ranges, interfaces and properties, structure layout and padding, exceptions, conditional code and suppressed warnings. Use when writing, changing or reviewing code that touches one of these topics. Not for plain logic edits, step chains or library lookups.
metadata:
  tcagent-inspired-by: language reference knowledge for PLC agents (what compiles is not what runs); rewritten for TcAgent, where the agent can read settings and prove behaviour with tests
  tcagent-version: "2"
---
# ST and runtime semantics

The compiler accepts much that breaks at run time: a timer that never runs out, a reference that points to freed memory, a
counter that loses its value after a download. This skill covers those places. Load only the topic files the task touches.

| Topic file | Read it when the code ... |
|---|---|
| `references/references.md` | uses `REFERENCE TO`, `REF=`, `POINTER TO`, `ADR`, `VAR_IN_OUT`, or keeps an address |
| `references/lifecycle.md` | has `FB_init`, `FB_reinit`, `FB_exit`, state in methods, or must survive an online change |
| `references/remanent.md` | uses `RETAIN` or `PERSISTENT`, or must keep a value after a restart or power loss |
| `references/multitask.md` | shares data between tasks, or calls a block from more than one task |
| `references/memory.md` | uses `__NEW`, `__DELETE` or a dynamic-memory library |
| `references/strings-arrays.md` | works with array bounds, `ARRAY[*]`, string lengths, UTF-8 or long strings |
| `references/expressions.md` | guards an access in a condition, converts between types, or can overflow |
| `references/oop.md` | uses `EXTENDS`, `IMPLEMENTS`, properties, interfaces, `VAR_GENERIC CONSTANT`, or assigns FB instances |
| `references/layout.md` | compares or copies structures as bytes, exchanges them with ADS, an HMI, a fieldbus or a file, uses `pack_mode`, `UNION`, or must run on 32 and 64 bit |
| `references/exceptions.md` | uses `__TRY`/`__CATCH`/`__FINALLY` or `F_RaiseException`, or must keep running after a run-time error |
| `references/pragmas.md` | uses `{IF}`/`{define}`, compiler defines, `{warning disable}`, or message pragmas |

## Steps

1. **Read** the object, its callers and the declarations it uses (`tc_plc_read`, `tc_find_references`, `tc_goto_definition`).
   Done when you know which topics of the table apply.
2. **Find the facts, do not assume them.** Behaviour often depends on the target and its settings. Get them from the project:

   | Fact | Where |
   |---|---|
   | Which task calls the code, its cycle time and priority | `tc_task action=list`, `tc_find_references` of the program or instance |
   | TwinCAT build (many rules changed with 4024 and 4026) | `tc_twincat_version` |
   | A PLC project or task setting | the project itself (`tc_xml_get`, `tc_tree`) |
   | Library and version that is really used | `tc_plc_references`, then `tc_lib_signatures` |
   | A value on the running PLC (only on an approved target) | `ads_read` |

   If no tool shows a fact the code depends on, ask the user. A default from a manual is not the value of this project.
3. **Write or review** with the topic file. The project's coding rules (`tc_coding_rules`) decide names and layout.
4. **Prove what can be proven.** Limits, guards, conversions and lifecycle helpers can often be shown with a TcUnit test
   (`tc_test_skeleton`, `tc_test_run`; a test run activates and resets the PLC, so on a real machine ask first). Races, power
   loss and online change usually cannot be tested here: name them.
5. **Report** what was read, checked (`tc_check`), built, tested, and which operating cases stay untested (first download,
   download of a change, online change, restart, power loss, other task running at the same time).

## Keep it honest

- `tc_check` and `tc_build` prove that the code compiles, not that it behaves. Never say more.
- Do not add a lock, a pointer refresh or a persistent variable "to be safe" where the topic file says it is not needed: each
  one is code someone has to understand later.
- When a topic needs a decision the requirement does not make (what happens to a value after a reset, what a reader does while
  the writer holds the lock), ask instead of choosing.

Test tasks for this skill: `references/test-tasks.md`.
