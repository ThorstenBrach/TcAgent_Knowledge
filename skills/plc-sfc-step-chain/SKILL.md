---
name: plc-sfc-step-chain
description: Build or restructure an SFC step chain in TwinCAT 3 with fixed conventions - N/J step names in steps of 10, transitions that only compare _retVal, embedded step actions instead of IEC N actions, a timeout on every wait, main flow left and jumps to the right, wrapped step comments. Use when the user asks for a new step chain or sequence in SFC, or to change, extend, renumber or clean up an existing SFC POU. Not for step sequences the user wants in ST (plc-st-patterns).
metadata:
  tcagent-inspired-by: field practice with SFC step chains in machine building
  tcagent-version: "1"
---
# SFC step chains

A code-structure task. Never write ADS values or log in to the PLC for it. `tc_build`/`tc_activate` only when the user asks;
online checks are optional and need the user's OK. The project's coding rules (`tc_coding_rules`) win where they say more.

## Conventions

**1. Step names.** Three-digit numbers in steps of 10 from 000. Normal steps start with `N` (N000, N010 ...). A step that is the
target of a `JUMP` starts with `J` and keeps its place in the number range (N010, J020, N030). The initial step is N000, or J000
when something jumps to it. Leave gaps when inserting (N015 between N010 and N020 is fine). Step names are variables of the POU:
never the name of a variable, action or keyword. When a step is renamed, rename every `<Step>.X` / `<Step>.T` outside the chart
too (Cyclic action, HMI texts, tests) - find them with `tc_plc_search`.

**2. Transitions compare `_retVal` only.** Declare in the POU (keep the header comment, it explains the convention to the next reader):

```
// Step chain convention: each step's embedded action sets _retVal every cycle;
// the transitions after a step only compare _retVal, so exactly one of them is TRUE.
VAR
  /// result of the active step action, compared by the transitions
  _retVal : DINT;
END_VAR
VAR CONSTANT
  /// step finished, go on in the main flow
  OK : DINT := 0;
  /// step still working
  RUNNING : DINT := 1;
  /// first alternative exit, e.g. to the error step
  JUMP1 : DINT := 101;
  /// second alternative exit, e.g. back to idle on stop
  JUMP2 : DINT := 102;
  // JUMP3 := 103 ... as needed
END_VAR
```

Transitions are only `_retVal = OK`, `_retVal = JUMP1` ... - all logic lives in the step action. Alternative branches after a
step therefore exclude each other, because `_retVal` holds one value.

**3. Embedded step actions, not IEC action boxes.** Each step has its embedded action `_a<Step>_active` (e.g. `_aN010_active`),
inside the step, not an action box with qualifier N. Why: an IEC N action runs one more cycle after its step is left and can
overwrite `_retVal` of the next step; an embedded action runs only while its step is active. Pattern (conditions in brackets,
THEN on its own line, 2 spaces indent, English comments):

```
// step N010 (start conveyor): done when the conveyor runs at velocity
_retVal := RUNNING;
IF (ErrorActive)
THEN
  _retVal := JUMP1;
ELSIF (ConveyorInVelocity)
THEN
  _retVal := OK;
ELSIF (StopRequest)
THEN
  _retVal := JUMP2;
END_IF
```

Code that must run every cycle whatever the step (outputs from step flags, HMI step text, error priority) goes in a separate
action such as `Cyclic`. The body of an SFC POU is the chart, so the caller runs it right after the chart:
`Sequence(...); Sequence.Cyclic();`. Set outputs there from the step flags (`FillValve := N010.X;`), not in the step actions:
an output set in a step action keeps its value after the step is left until another step overwrites it. If the user does
not allow a change in the caller, say so, and set every output in every step action instead.

**4. Every wait has a timeout.** A wait on a sensor or feedback without one hangs forever when the sensor sticks (a blocked light
barrier gives no new edge). Use `<Step>.T > <timeout parameter>` or a TON in the step action, set an error cause and go `JUMP1`.

**5. Layout.** The main flow is the leftmost branch (the first `BRANCH` in the chain text). Jumps and error branches leave to the
right. Typical exits: `JUMP1` to the error step (a J step that waits for Reset), `JUMP2` back to idle on Stop. The last step of
the cycle ends with a `JUMP` back to the start of the cycle.

**6. Step comments.** Every step gets a short comment: what it does and when it is done, wrapped so it is readable in the SFC view:
- Read `%LOCALAPPDATA%\Beckhoff\TwinCAT\PlcEngineering\Options\TwinCAT PLC ControlUser.opt`, section
  `{9EECAD13-5008-41df-8D4B-C32990C15E8B}`: `PropertyWidth`, `StepHeight`, and `Show.Step.7d894980` must be `True` (comments shown).
  If the file cannot be read, assume PropertyWidth 6 and say so.
- One grid unit is the text editor font size; PropertyWidth 6 gives about 14 characters per line. Wrap at that width, about 4 lines.
- Set them with `tc_sfc action=comments comments={"N010":"Start conveyor\nDone: at\nvelocity"}` (`\n` = line break).
- `tc_sfc action=read` flattens the line breaks; check them with `tc_sfc action=xml`, attribute guid
  `7d894980-aeea-405c-a0f6-e2b26429c58f`. In the IDE, Ctrl+Enter makes a line break.

A complete small example (declaration, chain text, actions, comments): `references/example-chain.md`.

## Steps

1. **Read.** `tc_coding_rules`, `tc_sfc action=read`, the declaration with `tc_plc_read`, `tc_lessons action=search query="sfc embedded"`.
   Done when you know the steps, their actions and every use of `<Step>.X`/`.T` outside the chart. New chart: create the POU
   with `tc_plc_create language=SFC` (declaration included) and skip the search for outside uses.
2. **Backup.** `tc_export kind=plcopen` to `<solution>\.tcagent\backup\<POU>_before_<change>.xml`. No backup, no change
   (a POU created in this task needs none).
3. **Write the structure.** `tc_sfc action=write` with the whole chain (dryRun first): one `EMBEDDED _a<Step>_active` line under
   every step. Keep the existing `EMBEDDED` lines, also under renamed steps - otherwise the action loses its step. A new name
   creates the embedded action; give its code with `actionCode={"_aN010_active":"..."}`, change existing actions with
   `tc_plc_write`. Transitions only as `TRANSITION _retVal = ...`, no `ACTION N ...` lines.
   If `tc_sfc` answers "not an embedded action of any step of this chart" (or has no `actionCode` parameter), this TcAgent is
   older than the version that creates embedded actions: use `references/plcopen-embedded.md`.
4. **Comments.** Set the wrapped step comments (convention 6) and check them in `action=xml`.
5. **Check.** `tc_check` must report 0 errors (fix and repeat, see `plc-fix-compile`). Then `tc_sfc action=read`: every step
   has an `EMBEDDED` line, no `ACTION N` line is left, every transition is a `_retVal` comparison, every wait step has a timeout
   exit. Then `tc_save`.
6. **Hand over.** Show the chain, and say that a chart change usually needs a full download, not an online change.
   `tc_build`/`tc_activate` only on request.

Renumber only when the user asks: `tc_sfc action=renumber dryRun=true`, show the old/new table, then write. The tool gives all
steps one prefix: renumber with prefix N, then turn each jump target back into a J step with one call each
(`steps=N020 prefix=J start=20`, dryRun first). Check the table: every J step is a jump target, no N step is.

## Do not

- Write ADS values, log in, download or activate unless the user asks for it.
- Use IEC action boxes with qualifier N, or put logic into transitions.
- Wait on a sensor or feedback without a timeout.
- Leave long comments unwrapped.
- Delete action objects that look empty or unused - embedded actions do not show as calls; ask the user first.
- Name a step like a variable, action or keyword, or name an action exactly like its step.
