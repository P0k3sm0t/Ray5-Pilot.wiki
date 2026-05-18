# Ray5 Pilot Firmware Settings Usage Guide

## Naming Note

Firmware Settings was previously labeled Machine Settings. The route, API paths, and internal filenames may still use `machine_settings` or `/machine-settings` for compatibility.

This page reads, backs up, and edits Ray5/GRBL controller firmware `$` settings.

This guide explains how to use the Ray5 Pilot **Firmware Settings** page to view, back up, and carefully edit Ray5/GRBL controller settings.

The Firmware Settings page is intended for advanced users. These settings are stored on the laser controller, not just inside Ray5 Pilot.

---

## Safety Warning

## v1.1.2 Safety Note

Do not change firmware settings during a job or during communication-loss safety lockout.

If Ray5 Pilot recently lost communication during a possible active job, verify the Ray5 screen and machine state before using Firmware Settings.

Changing firmware settings can affect motion limits, homing, acceleration, travel, laser behavior, and overall machine safety. Use at your own risk!

Incorrect settings can cause:

- Unexpected movement
- Crashes into the frame
- Lost position accuracy
- Incorrect travel limits
- Homing problems
- Jobs running in the wrong area
- Laser behavior changes
- Failed jobs
- Equipment damage
- Fire or injury risk if unsafe jobs are run

Always back up your current settings before changing anything.

Only change values you understand.

Do not change multiple settings at once unless you know exactly what each setting does.

After changing settings, test carefully with small movements and simple safe jobs before running normal work.

---

## What the Firmware Settings Page Does

The Firmware Settings page lets Ray5 Pilot read and edit Ray5/GRBL controller settings.

It can:

- Read settings from the controller using `$$`
- Display settings in a table
- Show descriptions and units for common GRBL settings
- Show unknown firmware-specific settings
- Download a raw backup of the current settings
- Track changed rows
- Save only changed settings
- Validate safe `$number=value` commands before sending them

The Firmware Settings page does **not** expose factory reset commands.

Commands such as these are not provided on the page:

```text
$RST=$
$RST=#
$RST=*
```

---

## Opening the Firmware Settings Page

Start Ray5 Pilot and open the web interface:

```text
http://127.0.0.1:5050
```

Use the navigation link:

```text
Firmware Settings
```

The page should load a table of settings after reading the Ray5 controller.

---

## Before You Change Anything

Before editing firmware settings:

1. Make sure the Ray5 is powered on.
2. Make sure Ray5 Pilot shows the Ray5 as connected.
3. Confirm System Check shows Ray5 HTTP/WebSocket status working.
4. Open the Firmware Settings page.
5. Click **Refresh from Ray5**.
6. Confirm settings appear in the table.
7. Click **Download Backup**.
8. Save the backup file somewhere safe.

Do not skip the backup step.

---

## Downloading a Backup

Click:

```text
Download Backup
```

Ray5 Pilot downloads the raw `$$` settings output.

The backup filename is similar to:

```text
ray5_machine_settings_backup_YYYYMMDD_HHMMSS.txt
```

Keep this file. It lets you restore values manually if you need to undo a change.

A backup may contain lines like:

```text
$0=10
$1=25
$30=1000
$32=1
$100=80.000
$101=80.000
$130=400.000
$131=360.000
```

---

## Understanding the Table

The Firmware Settings table includes:

- Setting
- Description
- Current value
- New value
- Unit / Notes
- Status

Example:

```text
$130 | X max travel | 400.000 | [400.000] | mm
```

The **Current value** is what the controller reported.

The **New value** field is where you can type a replacement value.

Rows that you change are highlighted.

Only changed rows are saved.

---

## Refresh From Ray5

Click:

```text
Refresh from Ray5
```

This sends:

```text
$$
```

Ray5 Pilot then collects the controller response and updates the table.

Some Ray5/ESP3D responses arrive asynchronously through the WebSocket stream. Ray5 Pilot collects those response lines for a short time so settings can still load even if the immediate HTTP response only says:

```text
ok
```

If settings do not appear, check the raw `$$` output section on the page.

---

## Raw $$ Output

The raw output section shows what Ray5 Pilot received from the controller.

This is useful for troubleshooting.

Expected GRBL-style settings look like:

```text
$0=10
$1=25
$30=1000
$32=1
$100=80.000
$101=80.000
$130=400.000
$131=360.000
```

If the raw output only shows `ok`, wait a few seconds and refresh again.

If no settings appear:

- Confirm the Ray5 is online.
- Confirm WebSocket is working.
- Confirm PAGEID is captured.
- Restart Ray5 Pilot.
- Power-cycle the Ray5.

---

## Editing a Setting

To edit a setting:

1. Find the setting in the table.
2. Click the **New value** field.
3. Type the new numeric value.
4. Confirm the row highlights as changed.
5. Review the change carefully.
6. Click **Save Changed Settings** only when ready.

Example:

```text
$130 X max travel
Current value: 400.000
New value: 395
```

This would send:

```text
$130=395
```

Changing `$130` does not move the laser by itself. It changes the controller's stored X max travel value.

---

## Saving Changed Settings

Click:

```text
Save Changed Settings
```

Ray5 Pilot shows a confirmation prompt with the exact commands that will be sent.

Example:

```text
Apply 1 firmware setting change?

$130=395

Changing controller settings can affect motion, limits, homing, and laser behavior. Continue?
```

Review the commands carefully.

If anything looks wrong, cancel.

When confirmed, Ray5 Pilot sends only the changed rows.

It does not resend every setting.

---

## Reset Unsaved Changes

If you typed a value but do not want to save it, click:

```text
Reset Unsaved Changes
```

This restores the editable values to the current values from the last refresh.

This does not change the controller.

---

## Common GRBL Settings

These are common GRBL settings you may see.

### Laser Power Settings

```text
$30 = Maximum spindle/laser value
$31 = Minimum spindle/laser value
$32 = Laser mode
```

Typical notes:

- `$30` affects the maximum S-value expected by the controller.
- `$31` is usually the minimum S-value.
- `$32=1` usually means laser mode is enabled.

Be careful changing these values. Incorrect values can affect laser power behavior.

### Steps Per Millimeter

```text
$100 = X steps/mm
$101 = Y steps/mm
$102 = Z steps/mm
```

These affect motion calibration.

Changing them incorrectly can make movement distances wrong.

### Maximum Rate

```text
$110 = X max rate
$111 = Y max rate
$112 = Z max rate
```

These affect maximum movement speed.

Changing them too high can cause missed steps, grinding, or unreliable motion.

### Acceleration

```text
$120 = X acceleration
$121 = Y acceleration
$122 = Z acceleration
```

These affect how quickly the machine accelerates.

Changing them too high can cause skipped steps or harsh motion.

### Travel Limits

```text
$130 = X max travel
$131 = Y max travel
$132 = Z max travel
```

These define machine travel limits.

Changing them can affect soft limits, bounds, center movement, and where jobs are allowed to run.

### Homing and Limits

```text
$20 = Soft limits
$21 = Hard limits
$22 = Homing cycle
$23 = Homing direction invert
$24 = Homing locate feed rate
$25 = Homing seek rate
$26 = Homing debounce
$27 = Homing pull-off
```

These can affect homing and limit switch behavior.

Be very careful with these settings.

---

## Suggested Safe Testing Method

When testing a firmware setting change:

1. Download a backup.
2. Change only one setting.
3. Save the change.
4. Refresh from Ray5 and confirm the new value.
5. Restart Ray5 Pilot if needed.
6. Use a very small jog move, such as 1 mm or 5 mm.
7. Confirm movement is normal.
8. Run a very small low-power test job before running normal jobs.

Do not test new settings with a large full-bed job.

---

## Restoring a Previous Value

To restore a setting:

1. Open your backup text file.
2. Find the original value.
3. Enter that original value in the Firmware Settings page.
4. Save only that changed row.
5. Refresh from Ray5 to confirm the value was restored.

Example backup line:

```text
$130=400.000
```

To restore it, set `$130` back to:

```text
400.000
```

---

## What Not To Do

Do not change settings randomly.

Do not change many settings at once.

Do not change homing, limits, acceleration, or travel settings unless you understand the effect.

Do not run a full-size job immediately after changing settings.

Do not use firmware settings as a substitute for proper job setup in your laser software.

Do not attempt factory resets unless you fully understand the consequences and have a backup.

---

## Troubleshooting

### Settings Page Loads Zero Settings

Check the raw `$$` output block.

If it only shows:

```text
ok
```

then the settings may not have been captured yet.

Try:

- Click **Refresh from Ray5** again.
- Wait a few seconds.
- Confirm Ray5 WebSocket is reachable.
- Confirm PAGEID captured is Yes.
- Restart Ray5 Pilot.
- Power-cycle the Ray5.

### Save Button Does Nothing

Check:

- At least one row has a changed value.
- The value is numeric.
- The row is highlighted as changed.
- The confirmation prompt was accepted.

### Value Is Rejected

Ray5 Pilot only allows safe numeric `$number=value` setting commands from the Firmware Settings page.

Rejected values may include:

- Empty values
- Non-numeric text
- Command separators
- Newlines
- Arbitrary commands
- Reset commands

### Value Saves But Does Not Change

Try:

- Refresh from Ray5 again.
- Check the raw response.
- Confirm the controller accepted the command.
- Power-cycle the Ray5 only if you know the setting requires restart.
- Check whether the setting is firmware-supported.

---

## Summary

The Firmware Settings page is powerful and should be used carefully.

Best practice:

```text
Refresh from Ray5
Download Backup
Change one setting
Review the exact command
Save changed setting
Refresh again
Test carefully
```

If you are unsure what a setting does, do not change it.
