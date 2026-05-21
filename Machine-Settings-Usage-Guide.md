# Ray5 Pilot GRBL Settings Guide

The **GRBL** page reads, backs up, edits, and saves Ray5/GRBL controller `$` settings.

The page was previously called Firmware Settings. Some internal routes and file names may still use `machine_settings` for compatibility.

---

## What the GRBL Page Does

The GRBL page can:

- Read controller settings using `$$`
- Display known GRBL settings with descriptions and units
- Show current values and editable new values
- Track changed rows
- Save changed settings back to the controller
- Download a manual settings backup
- Automatically create a local backup before saving
- Show status for saved, failed, or unchanged rows

---

## Safety Warning

GRBL settings affect machine behavior. Incorrect settings can cause:

- Wrong travel distance
- Homing problems
- Incorrect work area limits
- Unexpected movement direction
- Crashes into the frame
- Unsafe laser behavior
- Failed jobs

Only change settings you understand. Test carefully after saving.

---

## Automatic Backups

Before saving changed GRBL settings, Ray5 Pilot creates a local backup automatically.

Default backup folder:

```text
backups/grbl/
```

Manual backup downloads are separate. A downloaded backup goes to your browser download folder, while automatic backups are stored locally in the project backup folder.

Backup retention keeps only the newest configured number of backups. The default is:

```text
max_keep_backups = 15
```

---

## Reading Settings

Open the GRBL page and choose the refresh/read action.

Ray5 Pilot sends:

```text
$$
```

The Ray5 returns settings such as:

```text
$0=3
$1=250
$100=80.000
$130=400.000
$131=365.000
```

Ray5 Pilot displays these in a table with descriptions where known.

---

## Editing Settings

To change a setting:

1. Find the row.
2. Change the value in the new value field.
3. Review the changed row.
4. Click **Save Changed Settings**.
5. Wait for the save result.
6. Refresh settings and confirm the value.

Ray5 Pilot saves only changed settings.

---

## Save Result Status

Rows may show statuses such as:

- Saved
- Failed
- Validation error
- Unchanged

If a save fails, check the Raw/console output and the app log.

---

## Good Testing Practice

Use the Ray5 emulator for first tests.

For real hardware:

1. Make a manual backup.
2. Change only one setting.
3. Save.
4. Restart/reconnect if needed.
5. Test small motion safely.
6. Restore from backup if needed.

---

## Common Useful GRBL Settings

Examples of common settings:

```text
$100 / $101 = steps per mm
$110 / $111 = max rate
$120 / $121 = acceleration
$130 / $131 = max travel
$30        = maximum spindle/laser value
$32        = laser mode
```

Do not change these unless you understand their effect.
