# Example: a small station chain

Idle, start, wait for a part with a timeout, work, error step. Names are examples; follow the project's coding rules.

## Declaration (additions)

```
// Step chain convention: each step's embedded action sets _retVal every cycle;
// the transitions after a step only compare _retVal, so exactly one of them is TRUE.
VAR
    /// result of the active step action, compared by the transitions
    _retVal : DINT;
    /// error cause, latched by the step that detected it, cleared by Reset in the error step
    ErrorCause : DINT;
END_VAR
VAR CONSTANT
    /// step finished, go on in the main flow
    OK : DINT := 0;
    /// step still working
    RUNNING : DINT := 1;
    /// to the error step
    JUMP1 : DINT := 101;
    /// back to idle on stop
    JUMP2 : DINT := 102;
    /// error cause: no part arrived in time
    PART_TIMEOUT : DINT := 1;
    /// error cause: work took too long
    WORK_TIMEOUT : DINT := 2;
END_VAR
```

## Chain (`tc_sfc action=write`)

```
STEP J000 INITIAL
  EMBEDDED _aJ000_active
ALTERNATIVE
  BRANCH
    TRANSITION _retVal = OK
  BRANCH
    TRANSITION _retVal = JUMP1
    STEP J040
      EMBEDDED _aJ040_active
    TRANSITION _retVal = OK
    JUMP J000
END_ALTERNATIVE
STEP N010
  EMBEDDED _aN010_active
ALTERNATIVE
  BRANCH
    TRANSITION _retVal = OK
  BRANCH
    TRANSITION _retVal = JUMP1
    JUMP J040
  BRANCH
    TRANSITION _retVal = JUMP2
    JUMP J000
END_ALTERNATIVE
STEP J020
  EMBEDDED _aJ020_active
ALTERNATIVE
  BRANCH
    TRANSITION _retVal = OK
  BRANCH
    TRANSITION _retVal = JUMP1
    JUMP J040
  BRANCH
    TRANSITION _retVal = JUMP2
    JUMP J000
END_ALTERNATIVE
STEP N030
  EMBEDDED _aN030_active
ALTERNATIVE
  BRANCH
    TRANSITION _retVal = OK
  BRANCH
    TRANSITION _retVal = JUMP1
    JUMP J040
END_ALTERNATIVE
JUMP J020
```

J000 (jumped to from Stop and from the error step), J020 (start of the cycle) and J040 (error) are jump targets, so they start
with J. The main flow J000 - N010 - J020 - N030 is the first branch everywhere; every exit leaves to the right. The error step
sits in the right branch of the initial step.

## Step actions (`actionCode`, or `tc_plc_write` for existing ones)

```
// step J000 (idle): done on Start; an active error leads to the error step
_retVal := RUNNING;
IF ErrorActive
THEN
    _retVal := JUMP1;
ELSIF StartRequest
THEN
    _retVal := OK;
END_IF
```

```
// step N010 (start conveyor): done when the conveyor runs at velocity
_retVal := RUNNING;
IF ErrorActive
THEN
    _retVal := JUMP1;
ELSIF ConveyorInVelocity
THEN
    _retVal := OK;
ELSIF StopRequest
THEN
    _retVal := JUMP2;
END_IF
```

```
// step J020 (wait for part): done when the part sensor reports a part; error after PartTimeout
_retVal := RUNNING;
IF ErrorActive
THEN
    _retVal := JUMP1;
ELSIF PartPresent
THEN
    _retVal := OK;
ELSIF J020.T > PartTimeout
THEN
    ErrorCause := PART_TIMEOUT;
    _retVal := JUMP1;
ELSIF StopRequest
THEN
    _retVal := JUMP2;
END_IF
```

```
// step N030 (work): done when the work is finished, error when it takes longer than WorkTimeout
_retVal := RUNNING;
IF ErrorActive
THEN
    _retVal := JUMP1;
ELSIF WorkDone
THEN
    _retVal := OK;
ELSIF N030.T > WorkTimeout
THEN
    ErrorCause := WORK_TIMEOUT;
    _retVal := JUMP1;
END_IF
```

```
// step J040 (error): outputs off (Cyclic); done when Reset clears the error
_retVal := RUNNING;
IF ResetRequest
THEN
    ErrorCause := 0;
    _retVal := OK;
END_IF
```

`ErrorActive` comes from the `Cyclic` action (error causes in order of priority, including `ErrorCause <> 0`); outputs are set
there from the step flags (`ConveyorRun := N010.X OR J020.X OR N030.X;`).

## Comments (`tc_sfc action=comments`, PropertyWidth 6 = about 14 characters per line)

```
{"J000": "Idle.\nWait for\nStart",
 "N010": "Start conveyor\nDone: at\nvelocity",
 "J020": "Wait for part\nDone: part in\nTimeout: error",
 "N030": "Work on part\nDone: work\nfinished",
 "J040": "Error: all off\nWait for\nReset"}
```
