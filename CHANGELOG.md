# Changelog

The knowledge has its own version numbers, independent of TcAgent. Every version names the TcAgent version it needs, because skills
and prompts use tools by name. Changes to `high` risk rules have their own section: they can fail a pipeline with `--fail-on high`.

## [Unreleased]

### Changed
- `plc-st-patterns`: the pattern blocks are named without type prefixes (`DebounceFB` instead of `FB_Debounce` ...), like
  their variables; the skill tells the agent to apply the project's naming style from `tc_coding_rules` (TcAgent setting
  "Naming style", needs TcAgent 0.64). Examples in `plc-debugging` and `plc-traceability` without prefixes.

### Added
- Skill `plc-st-semantics`: how ST and the runtime really behave where compiled code still fails on the machine - references and
  pointers, FB_init/FB_reinit/FB_exit and online change, RETAIN/PERSISTENT, data shared between tasks, `__NEW`/`__DELETE`,
  array bounds and strings, short-circuit and number ranges, interfaces and properties. One topic file per area, loaded only
  when needed; facts such as task, build and settings are read from the project instead of assumed; test tasks included.
- `plc-st-semantics`: topic files `layout.md` (alignment, padding that is not initialised, `pack_mode` for data that leaves
  the PLC, `UNION`, 32/64-bit types), `exceptions.md` (`__TRY`/`__CATCH`/`__FINALLY`, builds and platforms, catching is not
  handling) and `pragmas.md` (conditional compilation and what a build does not prove, `warning disable` only with the user's
  OK); `lifecycle.md` adds `call_after_init`, `init_on_onlchange` and `no_copy`, `oop.md` adds `VAR_GENERIC CONSTANT`; new
  test tasks.
- `plc-debugging`: timing faults read the task information (`CycleTimeExceeded`, `LastExecTime`, `RTViolation`).
- `plc-st-patterns`: `references/async-contracts.md` - asynchronous blocks differ (no Done, CommandAborted, Enable/Valid
  readers, file and ADS blocks); read the contract before adapting `async_call.st`.
- Skill `plc-sfc-step-chain`: build and restructure SFC step chains - N/J step names in steps of 10, transitions that only
  compare `_retVal`, embedded step actions instead of IEC actions with qualifier N, a timeout on every wait, main flow left and
  jumps to the right, wrapped step comments; example chart and a PLCopen fallback for TcAgent versions whose `tc_sfc write`
  cannot attach new embedded actions yet.

### Changed
- Skill descriptions end with "Not for ...", so a skill is not loaded for a task where another one fits; `plc-skill-authoring`
  asks for it.
- `plc-fix-compile`: a baseline of the errors that were there before; errors are reported as new, already there or unclear, and
  an older result never counts after a change.
- `plc-code-review`: checks for language traps (`plc-st-semantics`), for settings read from the project instead of assumed, and
  for symbols that only exist in another PLC project.
- `plc-multi-review` and workflow `project-review`: what to hand to a subagent and what it must return.
- Workflows `new-feature`, `bug-fix`, `refactoring`, `library-update`: the final report says how far each change is proven
  (read, checked, built, unit-tested, operator-tested, tested on the target or at the machine). `refactoring` proves a rename by
  an empty search for the old name; `library-update` keeps installed, referenced, documented and licensed apart;
  `io-commissioning` pairs variables and channels by direction and size, never by name alone, and reads the links back.
- Code examples (`plc-st-patterns`, `plc-sfc-step-chain`): 2 spaces indent instead of tabs, THEN on its own line, every condition
  in brackets.

## [1.2.0] - 2026-11-28

Needs TcAgent 0.53.0 or later.

### Changed
- `plc-skill-authoring` and `plc-retro`: knowledge and configuration files (lessons, skills, coding and risk rules, workflows,
  prompts, briefs, knowledge sources, feedback reports) are always written in English, regardless of the answer language -
  teams in several countries share and merge them. The README says so for this repository.

## [1.1.0] - 2026-11-08

Needs TcAgent 0.53.0 or later (`tc_advisor`, `tcagent-requires-module`, the checkpoint `spec-ok`).

### Added
- Advisor: prompts `advise` (a run in the chat - read, advise, hand over an order) and `advise-live` (at the running plant,
  read only; concludes only from values when the code may not match the PLC).
- Workflow `project-review` and prompt `review-prj`: the review of a whole PLC project - checks over everything, the hotspots
  confirmed by the user, deep reviews, a report; the findings become advice.
- Workflows: `bug-fix` (a signal that shows the fault, proven cause, fix, the same signal good), `safe-activation` (changes,
  backup, release by the user, load, check of the state), `online-change`, `refactoring`, `library-update`, `io-commissioning`.
- Skills: `plc-spec-review` (logic against the requirement before the first test), `plc-fix-compile`, `plc-alarm-diagnosis`,
  `plc-traceability`, `plc-multi-review`, `plc-st-patterns` (8 patterns that compile), `plc-skill-authoring`, `plc-retro` (what would make the next session
  better).
- Prompts: `activate-safely`, `check-logic`, `commission-io`, `diagnose-alarms`, `fix-bug`, `fix-compile`, `new-skill`, `online-change`,
  `refactor-safely`, `retro`, `review-multi`, `st-pattern`, `trace-requirements`, `update-library`.

### Changed
- `plc-debugging`: first a signal that shows exactly this fault, then the theory.
- `plc-code-review`: standards and requirement are checked and reported separately.
- `new-feature`: points to `plc-spec-review`, `plc-st-patterns` and `plc-fix-compile`. The specification is the checkpoint
  `spec-ok` (the user confirms it or skips it), and tests are always proposed, the user decides.
- Items that cannot work without a module name it (`tcagent-requires-module`), so they pause while it is switched off.
- Workflows after test runs with an agent on a local runtime: order of release and tests, the online change really arrived,
  Config mode for the I/O scan, library versions with `source=doc`.

## [1.0.0] - 2026-11-04

Needs TcAgent 0.52.0 or later.

### Added
- Skills: `plc-code-review`, `plc-debugging`, `requirements-interview`.
- Workflow: `new-feature`.
- Prompts: `check-coding-rules`, `commissioning-checklist`, `explain-object`, `review-object`, `test-fb`, `test-report`, `where-used`.
- Risk rules: `twincat-general` with 11 rules and 21 agent checks, several checks based on the Top 20 Secure PLC Coding Practices.

### High risk rules
- New: `hardcoded-credential`, `new-without-delete`.
