# GRBL

The GRBL page is for reading, backing up, and editing Ray5 controller `$` settings.

This page replaces the old Machine Settings wording. Use **GRBL** for controller firmware settings and **Settings** for Ray5 Pilot app settings.

## Open GRBL

Use the top navigation:

```text
GRBL
```

The route may still internally use `machine-settings` for compatibility, but the user-facing page is GRBL.

## What this page is for

Use GRBL when you need to:

- Read controller `$` settings.
- Back up current settings.
- Compare settings.
- Change a known numeric GRBL value.

Do not use it for normal Ray5 Pilot app settings. Those are on [Settings](Settings).

## Current layout

Use the sidebar to choose **Motion & Travel**, **Homing & Limits**, **Laser**, **Controller**, **All settings**, or **Diagnostics**. Search by description or `$` code across all categories. Grouped views normally hide Z-only settings; search or **Show Z-axis settings** makes them available. Unknown firmware settings retain numeric editors rather than guessed labels/options.

Machine/firmware/network details are expandable at the top. Diagnostics contains collapsed raw `$$` and `$I` replies. Navigation and searching do not write settings.

## Read, edit, review, apply

1. Click **Read from Ray5** and wait for a successful complete read.
2. Edit locally. Pending changes remain when switching categories; **Changed only** helps inspect them.
3. Click **Review changes** to compare old/requested values and the exact commands.
4. Only **Apply reviewed changes** sends writes. Pilot creates an automatic backup first; backup failure blocks saving.
5. Read-back verification marks matching values **Verified**. Failed/missing/mismatched settings retain their requested edits and an explanation. A failed verification read requires a successful new read before another apply.

**Discard changes** or a row's **Undo** restores its last controller value. A refresh with pending edits asks before replacing them. **Download backup** exports the last successfully loaded settings, never unsaved drafts. Verify downloads are saved before relying on them.

## Complete-read checks

Pilot waits for an `ok` after the last settings payload plus a short settle interval, not an earlier HTTP acknowledgement. It requires core GRBL keys and the last complete key set for the same device. Incomplete dumps are retried once; if still incomplete, the read fails rather than publishing a partial table or partial backup. The expected total depends on firmware, not a hardcoded setting count. `$I` identity reads also wait for their ordered reply.

If a read fails, inspect Diagnostics, wait until the machine is idle, and retry. Do not unlock, reset, or change firmware settings merely to repair an incomplete read.

## Before changing anything

1. Back up the current settings.
2. Change only one or two values at a time.
3. Write down what you changed.
4. Test carefully.
5. If something behaves wrong, stop safely and compare against the backup before deliberately restoring known values. A downloaded file is not an automatic one-click restore guarantee.

## Safety notes

GRBL settings can affect:

- Travel limits
- Homing
- Acceleration
- Max speed
- Steps/mm
- Laser mode
- Spindle/laser power behavior

Wrong values can cause crashes, wrong scale, missed steps, or unsafe laser behavior.

## Troubleshooting

| Problem | Fix |
|---|---|
| GRBL page cannot load settings | Check HTTP/WebSocket connection and retry a complete read while idle; do not change settings to fix transport failures |
| Only a few settings appear in raw output | The dump was incomplete; use a fresh successful read, not the partial output as a backup |
| Requested value remains pending | The write failed or read-back did not match; inspect the error and current device value |
| Save is rejected | Key/value may not be numeric or valid |
| Machine moves wrong distance | Restore previous steps/mm settings |
| Homing changed | Review homing-related `$` values |
| Laser power behavior changed | Review laser/spindle-related settings |
| Unsure what a value does | Do not change it until you verify it |
