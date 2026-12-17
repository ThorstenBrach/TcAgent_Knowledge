# Fallback: attach new embedded step actions via PLCopen XML

Only for TcAgent versions whose `tc_sfc action=write` answers "not an embedded action of any step of this chart" for a new
`EMBEDDED` line. Newer versions create and attach the action themselves - prefer that.

An embedded step action is an action object of the POU with the `sfc_embedded` addData, linked from its step by the step
attribute `700a583f-b4d4-43e4-8c14-629c7cd3bec8` (value = action name).

1. Write the chain (steps, transitions, jumps, comments) with `tc_sfc action=write` WITHOUT the new `EMBEDDED` lines - this
   version refuses the whole write while one of them is new. Keep `EMBEDDED` lines of actions that are already embedded.
2. Create the action objects with their code: `tc_plc_create kind=action` with parentPath = the POU, names `_a<Step>_active`
   (never exactly the step name: the step is a variable of the POU).
3. Export the POU to a work file: `tc_export kind=plcopen` (keep the backup from step 2 of the skill separate).
4. Edit the work file with a file tool or a small script. Change only the elements below and keep everything else byte for byte,
   including the CRLF line endings and the encoding of the export - a full rewrite makes the file hard to compare and can break
   the import. Check that the result is well-formed XML.
   - In the step's `sfc` element attributes add
     `<attribute guid="700a583f-b4d4-43e4-8c14-629c7cd3bec8">_a<Step>_active</attribute>`
     (the attribute list is `<attributes xmlns="">` in TwinCAT's export).
   - In `<actions>`, give each embedded action this addData (an existing objectid data may stay):
     `<data name="http://www.3s-software.com/plcopenxml/sfc_embedded" handleUnknown="implementation"><SFCEmbedded value="true"/></data>`
   - Remove the old IEC associations of these steps: `<connectionPointOutAction>` and `<actionBlock>` elements.
   - Keep the comment attribute `7d894980-aeea-405c-a0f6-e2b26429c58f` of every step.
   - Renamed actions: rename their entries in the trailing `<Object Name=...>` list too.
5. Import the edited file: `tc_import kind=plcopen existing=replace`, dryRun first.
6. `tc_sfc action=read` shows `EMBEDDED _a<Step>_active` under every step; continue with the check step of the skill.

If the import fails, restore the backup with `tc_import kind=plcopen existing=replace` and tell the user what TwinCAT reported.
