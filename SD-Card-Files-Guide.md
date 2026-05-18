# Ray5 Pilot SD Card Files Guide

This guide explains how to use the Ray5 Pilot **SD Card Files** card on the Dashboard, what each control does, how SD file upload/start/delete works, and how to troubleshoot SD card file listing problems.

The SD Card Files card manages files stored on the Ray5 SD card. It is separate from the **Imported Jobs** card, which manages local Ray5 Pilot job files.

---

## Safety Notice

Ray5 Pilot controls a laser engraver.

Before starting a file from the SD Card Files card:

- Confirm the file is laser G-code.
- Confirm the file was created for your Ray5 work area.
- Confirm speed, power, and passes are safe for your material.
- Confirm the material is positioned correctly.
- Use Frame or a safe preview workflow when possible.
- Keep eye protection, enclosure, ventilation, air assist, and fire safety in place.
- Never leave the laser unattended.
- SD auto-refresh pauses during active/busy states such as Run, Hold, Jog, Door, and communication-loss safety lockout.
- Manual Refresh remains available, but the Ray5 may not respond while the controller is busy.

Deleting SD files is permanent for the selected files on the Ray5 SD card. Confirm your selection before deleting.

---

## What the SD Card Files Card Does

The SD Card Files card shows files stored on the Ray5 SD card and provides controls for managing them.

Depending on your settings and Ray5 firmware support, it can be used to:

- Refresh the Ray5 SD file list
- Select files
- Clear selection
- Delete selected files
- Upload files directly to the SD card
- Start a selected file from the SD card
- Show SD storage summary if reported by the Ray5
- Preview files if supported by firmware

The SD Card Files card communicates with the Ray5 over the Ray5/ESP3D-style HTTP interface.

---

## Where the SD Card Files Card Is Located

The SD Card Files card is on the Ray5 Pilot Dashboard.

In the current Dashboard layout, it appears beside **Imported Jobs**.

```text
Imported Jobs | SD Card Files
```

Suggested screenshot placement:

```markdown
![Ray5 Pilot SD Card Files card](SD_CARD_FILES_IMAGE_URL)
```

Replace `SD_CARD_FILES_IMAGE_URL` with your uploaded GitHub image URL if you add a screenshot to the wiki.

---

## SD Files Settings Location

SD Card Files behavior is configured in:

```text
Settings → SD Files
```

Settings may include:

- Auto refresh seconds
- Show storage summary
- Enable start actions
- Enable delete actions
- Enable preview if firmware supports it

---

## Imported Jobs vs SD Card Files

These two Dashboard cards are related but different.

```text
Imported Jobs = files stored locally inside Ray5 Pilot
SD Card Files = files stored on the Ray5 SD card
```

Typical workflow:

```text
Laser software → Imported Jobs → Upload to SD → SD Card Files → Start
```

or:

```text
Laser software → Imported Jobs → Upload + Run
```

The SD Card Files card is for files that already exist on the Ray5 SD card or are uploaded directly to it.

---

## Required Ray5 Connection

The SD Card Files card requires the Ray5 to be reachable.

Important System Check items:

```text
Ray5 host configured: Yes
Ray5 HTTP reachable: Yes
PAGEID captured: Yes
SD card list working: Yes
```

If Ray5 HTTP is not reachable, SD Card Files cannot refresh or manage SD card files.

---

## Refresh SD Files

Click:

```text
Refresh SD Files
```

to reload the SD card file list from the Ray5.

Use Refresh when:

- Ray5 Pilot just started
- the Ray5 was powered on after Ray5 Pilot
- a file was uploaded
- a file was deleted
- the SD card was changed
- the file list looks stale

Ray5 Pilot may also refresh automatically depending on your Settings.

---

## Auto Refresh

## v1.1.2 SD Refresh Behavior

Starting in v1.1.2, SD Card Files auto-refresh is intentionally more cautious.

Auto-refresh is paused when Ray5 Pilot sees or suspects a busy/active state:

- `Run`
- `Hold`
- `Jog`
- `Door`
- communication-loss safety lockout
- offline/unknown state after a recent job start until safety state is resolved

Manual Refresh remains available, but if the controller is busy or communication-loss lockout is active, verify the Ray5 screen before forcing a refresh.

When the machine returns to a safe non-busy state, Ray5 Pilot waits briefly before resuming auto-refresh so the controller is not hammered immediately after a job finishes or reconnects.

The SD Files setting:

```text
Auto refresh seconds (0=manual)
```

controls automatic refresh behavior.

Examples:

```text
0  = manual refresh only
60 = refresh about every 60 seconds
```

If Ray5 Pilot starts before the laser is powered on, the SD Card Files list can update after the Ray5 becomes reachable.

Ray5 Pilot also has logic to trigger SD refresh when the system check changes from offline/unreachable to reachable.

## SD Auto-Refresh During Active Jobs

Ray5 Pilot can automatically refresh the SD Card Files list based on the setting:

```text
Settings → SD Files → Auto refresh seconds

---

## SD Card File Selection

The SD Card Files card can include checkboxes for selecting files.

Use selection when you want to:

- Delete selected files
- Start a selected file
- Track selected count
- Clear selection

### Select All

Selects all visible SD files.

Use with caution before deleting.

### Clear Selection

Clears selected files.

### Selected Count

Shows how many files are selected.

Use this to confirm you selected the intended number of files before deleting or starting actions.

---

## Upload Files to SD

The SD Card Files card may allow direct upload to the Ray5 SD card.

This is different from importing a file into Ray5 Pilot first.

### Direct SD Upload Workflow

1. Open the Dashboard.
2. Find the SD Card Files card.
3. Choose/upload a G-code file.
4. Ray5 Pilot sends the file to the Ray5 SD card.
5. Refresh SD Card Files if needed.
6. Confirm the file appears in the SD list.

### When to Use Direct SD Upload

Use direct SD upload when:

- You already have a finished G-code file.
- You want it copied straight to the Ray5 SD card.
- You do not need the local Imported Jobs workflow.

### When to Use Imported Jobs Instead

Use Imported Jobs when:

- You want Ray5 Pilot to stage files locally.
- You want watched-folder auto-import.
- You want imported job management.
- You want to frame/upload/upload+run from the local job list.

---

## Upload From Imported Jobs to SD

Another common workflow is:

```text
Imported Jobs → Upload
```

This sends the selected local imported job to the Ray5 SD card.

After uploading:

1. Refresh SD Card Files if needed.
2. Confirm the file appears in the SD list.
3. Start it from SD Card Files if desired.

---

## Upload + Run vs SD Start

### Imported Jobs → Upload + Run

Uploads the selected local imported file to the Ray5 SD card and starts it.

This can also arm job-mode timelapse if timelapse is enabled.

### SD Card Files → Start

Starts a file that already exists on the Ray5 SD card.

This can also arm job-mode timelapse if timelapse is enabled.

Use **SD Start** when the file is already present on the Ray5 SD card.

---

## Starting a File From SD

If start actions are enabled in Settings, you can start a selected SD file.

Before starting:

1. Confirm Ray5 is online.
2. Confirm the machine state is safe.
3. Confirm the selected filename is correct.
4. Confirm the file is laser-safe.
5. Confirm material placement.
6. Confirm the job is intended for your current origin/work area.
7. Keep supervision and safety equipment in place.

Then click the SD start control.

### Start Actions Setting

Start actions can be enabled/disabled in:

```text
Settings → SD Files → Enable start actions
```

If start controls are missing or disabled, check that setting.

---

## Deleting SD Files

If delete actions are enabled in Settings, you can delete selected files from the Ray5 SD card.

### Delete Workflow

1. Select one or more SD files.
2. Click **Delete Selected**.
3. Confirm the delete prompt.
4. Ray5 Pilot sends delete requests to the Ray5.
5. Refresh SD Card Files.
6. Confirm the files are gone.

### Warning

Deleting SD files removes them from the Ray5 SD card.

It does not delete the original source file from your laser software folder unless that file is also selected/deleted elsewhere.

It does not delete local Imported Jobs unless you delete those separately.

### Delete Actions Setting

Delete actions can be enabled/disabled in:

```text
Settings → SD Files → Enable delete actions
```

---

## Storage Summary

If enabled and supported by the Ray5 firmware, the SD Card Files card can show SD card storage information.

Setting:

```text
Settings → SD Files → Show storage summary
```

The Ray5 must report storage details for this to work.

If the Ray5 does not report storage details, the summary may be blank or unavailable.

---

## Preview Support

Some firmware may support file preview behavior.

Setting:

```text
Settings → SD Files → Enable preview (if firmware supports it)
```

If your Ray5 firmware does not support preview, this setting may not show useful output.

Do not rely on preview alone for safety. Verify files and frame jobs when possible.

---

## Filename Length Note

Ray5 Pilot can upload files with long filenames, but the Longer Ray5 touchscreen may not display long filenames clearly.

If you want to select and run a file directly from the Ray5 screen, keep the full filename:

```text
24 characters or less, including the extension
```

Ray5 Pilot includes an Upload setting:

```text
Auto-shorten long Ray5 filenames
```

When enabled, uploaded filenames longer than 24 characters are shortened to 24 characters or less while preserving the extension when possible.

Example screen-friendly filename:

```text
test_grid_390x360.gcode
```

Long filename example:

```text
large_alignment_grid_390x360_final.gcode
```

This may upload successfully, but may not display clearly on the Ray5 screen.

---

## Timelapse Behavior With SD Start

When timelapse is enabled, starting a file from the SD Card Files card can arm job-mode timelapse.

Expected job-mode behavior:

```text
Run  → start/resume capture
Hold → pause capture
Run  → resume capture
Idle → stop and save
```

Important:

```text
SD Card Files → Start can arm timelapse
Imported Jobs → Upload only does not arm timelapse
Imported Jobs → Upload + Run can arm timelapse
```

---

## Common SD Card Files Workflow

A typical SD card workflow:

1. Prepare G-code in your laser software.
2. Import the file into Ray5 Pilot or upload directly to SD.
3. Refresh SD Card Files.
4. Confirm the file appears.
5. Select the file.
6. Confirm machine state is safe.
7. Start the file from SD.
8. Monitor the job.

Workflow example:

```text
Laser software
→ export G-code
→ Ray5 Pilot Imported Jobs
→ Upload to SD
→ SD Card Files
→ Start
```

or:

```text
Laser software
→ export G-code
→ SD Card Files direct upload
→ Start
```

---

## Recommended First SD Test

Before using SD Start for real jobs, test with a small simple file.

Example test file:

```text
20 mm square
Low power
Fast speed
Single pass
M5 at end
```

Test steps:

1. Upload the small test file to SD.
2. Refresh SD Card Files.
3. Confirm it appears.
4. Start it from SD only when supervised.
5. Confirm Stop Job behavior is understood.
6. Delete the test file when done if you no longer need it.

---

# Troubleshooting

## SD Card Files List Is Empty

Check:

- Ray5 is powered on.
- Ray5 is connected to the network.
- Ray5 HTTP reachable is Yes.
- SD card is inserted.
- SD card is readable from the Ray5 screen.
- Click **Refresh SD Files**.
- Wait a few seconds after Ray5 powers on.

## SD Card List Working Shows No

System Check item:

```text
SD card list working: No
```

Possible causes:

- Ray5 HTTP is not reachable.
- SD card is missing.
- Ray5 SD file API did not respond.
- Ray5 just powered on and is not ready.
- Network issue.

Try:

1. Confirm Ray5 HTTP reachable is Yes.
2. Click Refresh SD Files.
3. Power-cycle the Ray5.
4. Restart Ray5 Pilot.
5. Confirm the SD card works from the Ray5 touchscreen.

## SD Files Do Not Auto-Refresh After Ray5 Turns On

If Ray5 Pilot started before the Ray5 was powered on:

1. Wait 15–30 seconds after powering on the Ray5.
2. Watch System Check.
3. Confirm Ray5 HTTP reachable becomes Yes.
4. Confirm SD card list working becomes Yes.
5. If the list does not update, click Refresh SD Files.

## Upload to SD Fails

Check:

- Ray5 powered on.
- Ray5 HTTP reachable is Yes.
- PAGEID captured is Yes.
- SD card inserted.
- File is laser-safe G-code.
- File extension is supported.
- Filename is valid.
- File is not locked by another program.

Try:

- Shorten the filename.
- Enable auto-shortening for long Ray5 filenames.
- Upload a small simple test file.
- Restart Ray5 Pilot.
- Power-cycle the Ray5.

## File Uploads But Does Not Appear

Try:

- Click Refresh SD Files.
- Wait a few seconds and refresh again.
- Check whether filename was shortened/sanitized.
- Check the Ray5 screen.
- Check logs for upload completion.
- Confirm the file extension is visible in the SD list.

## Start From SD Fails

Check:

- Start actions are enabled in Settings.
- Ray5 is online.
- PAGEID captured is Yes.
- Selected file exists in SD Card Files.
- Machine is not in Alarm, Door, Hold, or Offline state.
- File path/name matches what the Ray5 expects.
- SD file list is refreshed.

## Delete From SD Fails

Check:

- Delete actions are enabled in Settings.
- File is selected.
- Ray5 is online.
- SD card is not locked or failing.
- File is not currently running.
- Refresh the file list after deletion.

## Wrong File Starts

Possible causes:

- SD list was stale.
- Filename was shortened.
- Similar filenames exist.
- Ray5 touchscreen display truncated a long filename.
- File selection changed.

Fixes:

- Refresh SD Card Files.
- Use shorter unique filenames.
- Enable auto-shortening for long names.
- Delete old duplicate test files.
- Confirm the selected filename before pressing Start.

If the SD Card Files Guide has a troubleshooting section, add this:

```markdown
### SD Card Files Says Busy or Does Not Auto-Refresh

If the Ray5 is running, paused, jogging, in Door state, or in communication-loss safety lockout, SD auto-refresh may be paused.

This is expected behavior.

Check:

- whether the Ray5 is currently running a job
- whether the Ray5 is paused or holding
- whether the Status card shows communication-loss safety lockout
- whether SD Files auto-refresh seconds is set to `0`
- whether the Ray5 is reachable on the network

Recommended steps:

1. Wait for the Ray5 to return to `Idle`.
2. Verify the Ray5 screen.
3. Clear communication-loss safety lockout if it is active and the machine is safe.
4. Click **Refresh** manually.
5. If needed, restart Ray5 Pilot or power-cycle the Ray5 after confirming it is safe.

---

# Best Practices

- Refresh SD files before starting a job.
- Use short unique filenames.
- Keep filenames 24 characters or less if using the Ray5 touchscreen.
- Use Imported Jobs for staged local workflows.
- Use direct SD upload for quick file transfer.
- Do not start files you have not verified.
- Keep SD file list clean by deleting old test files.
- Use small test jobs when troubleshooting.
- Always supervise the laser.
- Keep Stop Job accessible during a run.

---

# Summary

The SD Card Files card manages files stored on the Ray5 SD card.

Use it to:

```text
Refresh SD files
Upload files to SD
Select files
Start files from SD
Delete SD files
Check SD card listing behavior
```

Use Imported Jobs when you want local staging and watched-folder workflows.

Use SD Card Files when you want to manage or start files already stored on the Ray5 SD card.
