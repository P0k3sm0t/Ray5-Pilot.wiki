# Ray5 Pilot Imported Jobs and Watched Folder Guide

This guide explains how to use the **Imported Jobs** workflow in Ray5 Pilot, including manual imports, the watched folder, auto-import behavior, upload options, framing, Upload + Run, and file cleanup.

The Imported Jobs card is useful when you want to prepare laser G-code outside of Ray5 Pilot, bring it into the local Ray5 Pilot job list, then decide whether to frame, upload, upload and run, or delete the file.

---

## Safety Notice

Ray5 Pilot controls a laser engraver. Always verify files before running them.

Before using **Upload + Run** or starting a file:

- Confirm the file is laser G-code.
- Confirm the file is meant for your Ray5 work area.
- Confirm speed, power, and passes are safe for your material.
- Confirm the material is positioned correctly.
- Use **Frame** when possible.
- Keep eye protection, enclosure, ventilation, air assist, and fire safety in place.
- Never leave the laser unattended.

Ray5 Pilot includes a 3D-printer G-code safety scanner, but it does not replace user judgment.

---

## What Imported Jobs Are

**Imported Jobs** are G-code files stored locally inside Ray5 Pilot before being uploaded or run on the Ray5.

Typical uses:

- Store files prepared in laser software.
- Review or frame a job before upload.
- Upload files to the Ray5 SD card.
- Use **Upload + Run** for a direct workflow.
- Delete local imported files after they are no longer needed.

Imported Jobs are separate from the Ray5 SD card file list.

```text
Imported Jobs = local Ray5 Pilot job list
SD Card Files = files stored on the Ray5 SD card
```

---

## Basic Imported Jobs Workflow

## v1.1.2 Job Start Safety Tracking

When a job is started from Imported Jobs, Ray5 Pilot records recent job activity.

This helps communication-loss safety lockout decide whether the machine may still be active if Wi-Fi, WebSocket, or HTTP communication drops before Ray5 Pilot confirms the machine returned to `Idle`.

This tracking does not change normal Imported Jobs workflow. It only improves safety behavior during uncertain reconnect situations.

The normal workflow is:

```text
Laser software → G-code file → Imported Jobs → Frame / Upload / Upload + Run
```

Step-by-step:

1. Create or prepare the job in your laser software.
2. Export or save the job as laser G-code.
3. Bring the G-code into Ray5 Pilot:
   - save directly to the watched folder for auto-import, or
   - manually import the file from the Dashboard.
4. Confirm the file appears in **Imported Jobs**.
5. Select the file.
6. Use **Frame** to check placement if needed.
7. Use **Upload** to send it to the Ray5 SD card, or use **Upload + Run**.
8. Monitor the job through Ray5 Pilot.

---

## Watched Folder Auto-Import

The watched folder is one of the easiest ways to move files from your laser software into Ray5 Pilot.

Instead of exporting a file somewhere else and then manually importing it, you can save/export the G-code directly into Ray5 Pilot's watched folder.

Ray5 Pilot watches that folder and automatically imports new compatible G-code files into the **Imported Jobs** list.

### Why Use the Watched Folder

Using the watched folder can make the workflow faster:

```text
Export from laser software → watched folder → auto-import into Ray5 Pilot
```

Benefits:

- Fewer manual steps.
- No need to browse for the file every time.
- Faster repeat workflow when testing or iterating.
- Imported Jobs list updates automatically while the Dashboard is open.

---

## Watched Folder Workflow

Use this workflow when your laser software lets you choose where to save/export G-code.

1. In Ray5 Pilot, check or configure the watched folder location in Settings.
2. In your laser software, choose **Save G-code**, **Export G-code**, or similar.
3. Select the Ray5 Pilot watched folder as the save location.
4. Save the file.
5. Return to Ray5 Pilot.
6. The file should appear automatically in **Imported Jobs**.
7. Select the file and choose your next action:
   - Frame
   - Upload
   - Upload + Run
   - Delete

Example workflow:

```text
LightBurn or other laser software
→ Save G-code to watched_gcode
→ Ray5 Pilot auto-imports the file
→ File appears in Imported Jobs
```

---

## Manual Import Workflow

Manual import is useful when the file is saved somewhere outside the watched folder.

1. Open the Ray5 Pilot Dashboard.
2. Find the **Imported Jobs** card.
3. Click the import/browse control.
4. Choose your G-code file.
5. Confirm the file appears in Imported Jobs.
6. Select the file.
7. Use Frame, Upload, Upload + Run, or Delete.

Manual import is a good option when:

- You saved the file to Downloads or Desktop.
- You are testing files from different folders.
- You do not want your laser software saving directly into Ray5 Pilot's watched folder.

---

## Auto-Refresh Behavior

Ray5 Pilot is designed to reduce manual refreshing.

Imported Jobs can refresh automatically:

- after a successful manual import
- periodically while the Dashboard is open
- after files are added through watched-folder workflows

If a file does not appear immediately, wait a few seconds.

If it still does not appear, click **Refresh** in the Imported Jobs card.

---

## Imported Jobs Card Controls

The exact buttons may vary by version, but the Imported Jobs card generally supports:

- Refresh
- Select All
- Clear Selection
- Delete Selected
- Frame
- Upload
- Upload + Run
- File selection checkboxes
- Selected file count

### Refresh

Reloads the local Imported Jobs list.

Use this if:

- A file was just saved to the watched folder.
- The list looks stale.
- A file was removed or changed outside the browser.

### Select All

Selects all visible imported job files.

Useful before deleting multiple local imported jobs.

### Clear Selection

Clears all selected imported jobs.

### Delete Selected

Deletes selected files from the local Imported Jobs list.

This does not delete files from the Ray5 SD card unless the same file is separately selected/deleted from the SD Card Files card.

### Frame

Frames the selected job if the current Ray5 workflow supports it.

Use this to verify job position before running.

### Upload

Uploads the selected imported file to the Ray5 SD card.

This does not automatically start the job.

### Upload + Run

Uploads the selected file to the Ray5 SD card and starts the job.

Use this only after verifying the file and setup.

---

## Upload vs Upload + Run

### Upload

Use **Upload** when you want the file placed on the Ray5 SD card but do not want to start it immediately.

Good for:

- Preparing files ahead of time.
- Running the file later from the Ray5 screen.
- Uploading multiple files.
- Testing SD transfer without starting a job.

### Upload + Run

Use **Upload + Run** when you want Ray5 Pilot to upload the file and start the job.

Good for:

- Normal supervised workflow from Ray5 Pilot.
- Running a file immediately after export.
- Triggering automatic job-mode timelapse if timelapse is enabled.

Important:

```text
Imported Upload Only does not arm job-mode timelapse.
Imported Upload + Run can arm job-mode timelapse when timelapse is enabled.
```

---

## Filename Length and Ray5 Screen Display

Ray5 Pilot can upload long filenames, but the Longer Ray5 touchscreen may not display long filenames clearly.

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

This may upload successfully, but it may not display clearly on the Ray5 screen.

---

## Watched Folder and Duplicate Files

Ray5 Pilot may detect duplicate or changed files depending on the current file signature logic.

If you export the same filename again, Ray5 Pilot may need to decide whether the file is new, changed, or already imported.

Best practices:

- Use clear filenames.
- Use versioned filenames when testing:

```text
test_grid_v1.gcode
test_grid_v2.gcode
test_grid_v3.gcode
```

- Click Refresh if the list does not update.
- Delete old test imports when they are no longer needed.

---

## Rejected Files

Ray5 Pilot includes a safety scanner to help block obvious 3D-printer slicer G-code.

A file may be rejected if it contains:

- Hotend temperature commands
- Heated bed commands
- Extrusion moves
- 3D-printer slicer metadata
- Printer-only commands

Examples of commands that may indicate a 3D-printer file:

```text
M104
M109
M140
M190
E extrusion moves
```

If a file is rejected:

1. Confirm it was exported from laser software.
2. Check that it does not contain 3D-printer commands.
3. Re-export it as laser G-code.
4. Try importing again.

Do not run rejected files unless you fully understand why they were rejected.

---

## Recommended Workflow With Laser Software

For a smooth workflow:

1. Create the job in your laser software.
2. Set the correct Ray5 work area.
3. Set origin/start position correctly.
4. Set laser speed and power.
5. Save/export G-code directly to the Ray5 Pilot watched folder.
6. Wait for Ray5 Pilot to auto-import the file.
7. Select the file in Imported Jobs.
8. Frame the job.
9. Upload or Upload + Run.
10. Monitor the job through Ray5 Pilot.

Recommended pattern:

```text
Design → Export to watched folder → Auto-import → Frame → Upload + Run
```

---

## Recommended First Test

Before using the watched folder for real jobs, test with a small simple G-code file.

Example test job:

```text
20 mm square
Low power
Fast speed
Single pass
M5 at end
```

Test workflow:

1. Export the small test file to the watched folder.
2. Confirm it appears in Imported Jobs.
3. Select the file.
4. Frame the job.
5. Upload only.
6. Confirm it appears in SD Card Files.
7. If everything looks correct, test Upload + Run with supervision.

---

## Troubleshooting

### File Does Not Appear After Saving to Watched Folder

Try:

- Wait a few seconds.
- Click Refresh in Imported Jobs.
- Confirm the watched folder path is correct.
- Confirm the file extension is supported.
- Confirm the file is not still being written by the laser software.
- Confirm Ray5 Pilot is still running.
- Check logs for watcher/import messages.

### File Appears but Upload Fails

Check:

- Ray5 is powered on.
- Ray5 HTTP reachable is Yes.
- PAGEID captured is Yes.
- SD card is inserted.
- Filename is valid.
- File is not locked by another program.
- G-code is not rejected by the safety scanner.

### Upload + Run Uploads But Does Not Start

Check:

- Ray5 is online.
- SD file listing works.
- The uploaded filename is the one being started.
- The machine is not in Alarm, Door, Hold, or Offline state.
- Try Upload only, then start from SD Card Files.

### File Is Hard to Find on Ray5 Screen

Use shorter filenames or enable:

```text
Auto-shorten long Ray5 filenames
```

Keep filenames 24 characters or less including the extension for better Ray5 screen readability.

### Watched Folder Imports Too Many Test Files

Use Delete Selected in Imported Jobs to clean up old files.

You can also periodically clear test exports from the watched folder if needed.

---

## Best Practices

- Save/export directly to the watched folder for faster workflow.
- Use descriptive but short filenames.
- Keep filenames 24 characters or less if using the Ray5 touchscreen.
- Use Frame before running.
- Use Upload only when testing transfer behavior.
- Use Upload + Run only when ready to start.
- Keep the Dashboard open while testing watched-folder behavior.
- Delete old imported test jobs to keep the list clean.
- Always verify G-code before running.
- Always supervise the laser.

---

## Summary

Imported Jobs are the local staging area for Ray5 Pilot jobs.

The watched folder makes importing faster because you can save directly from your laser software into Ray5 Pilot's auto-import folder.

The recommended workflow is:

```text
Create job in laser software
Save/export G-code to watched folder
Ray5 Pilot auto-imports the file
Select it in Imported Jobs
Frame the job
Upload or Upload + Run
Monitor the job
```

Use the watched folder for speed, manual import for flexibility, and the SD Card Files card for files already stored on the Ray5.
