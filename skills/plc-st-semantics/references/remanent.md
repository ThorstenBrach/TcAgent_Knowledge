# RETAIN and PERSISTENT

## First decide what has to survive

"Keep the value between cycles" needs nothing: every variable of a block or program does that. Only "keep it after a restart,
a download or a power loss" needs `RETAIN` or `PERSISTENT`. Ask which events count, and what the machine does when the value is
missing or old.

| Event | Normal variable | RETAIN | PERSISTENT |
|---|---|---|---|
| Online change | kept | kept | kept |
| Download | initial value | kept | kept |
| Reset cold | initial value | kept | kept |
| Reset origin | initial value | initial value | initial value |

"Kept" means: if it was saved and could be loaded, and the variable still has the same name and type. A renamed or retyped
variable starts again from its initial value.

## How the value gets saved

- `RETAIN` needs retain memory that survives power loss on the target (for example NOVRAM with a retain handler). Without it,
  `RETAIN` keeps nothing.
- `PERSISTENT` data is written when TwinCAT stops normally. A power loss without a UPS that lets TwinCAT stop gives the values of
  the last normal stop. Saving in between is possible with the save block of Tc2_System; check its interface with
  `tc_lib_signatures` and call it on demand, not every cycle.
- Ask the user how the target is set up (UPS, retain memory); the project alone does not show it.

## After the start

- The PLC reports whether persistent data was loaded and whether it came from the backup file (`PlcAppSystemInfo`, flags for
  loaded and old boot data). Check them before using the values; read the declaration with `tc_goto_definition`.
- A value that was loaded is not the state of the machine. Never resume a movement or a sequence only because a step number
  came back.
- Check loaded values for plausibility (range, consistency), as the risk rules ask.

## Rules

- Persist the data, not the whole block instance: an instance also holds timers, handles and addresses.
- Never persist pointers, references, interfaces or handles: they are invalid after a download.
- `AT` cannot be combined with `RETAIN` or `PERSISTENT`; a `RETAIN` local in a function keeps nothing.
- Do not set a persistent value in the start code every time: it overwrites what was loaded.
- Before renaming or retyping a persistent variable, plan how the old value gets into the new one, and tell the user.
- Before a change to persistent data on a running machine, offer a backup (`tc_backup action=backup`, experimental - say so).
