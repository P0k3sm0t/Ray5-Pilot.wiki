# Ray5 Pilot Upload and Filename Compatibility Guide

This guide explains Ray5 Pilot upload behavior, filename handling, Ray5 screen filename limitations, upload settings, and best practices for keeping files compatible with the Longer Ray5.

---

## Safety Notice

Uploading a file to the Ray5 does not guarantee the file is safe to run.

Before running any uploaded file:

- Confirm it is laser G-code.
- Confirm the file was created for your Ray5 work area.
- Confirm speed, power, passes, and origin are correct.
- Confirm the material is positioned correctly.
- Use Frame when possible.
- Keep laser safety in place.
- Supervise the full job.

Ray5 Pilot includes a safety scanner, but you are still responsible for verifying files before running them.

---

## Upload Paths in Ray5 Pilot

## v1.1.2 Upload + Run Safety Note

When a file is started through Uploaded/Imported job workflows, Ray5 Pilot records recent job activity. If communication is lost before the machine is confirmed idle, Ray5 Pilot can enter communication-loss safety lockout.

This is intentional and helps prevent normal automatic behavior from resuming after reconnect until the user verifies the Ray5 screen and machine state.

Ray5 Pilot supports multiple upload workflows.

### Imported Jobs → Upload

Uploads a local imported job to the Ray5 SD card.

It does not start the job.

Use this when:

- You want the file on the SD card.
- You want to start later.
- You want to run the file from the Ray5 screen.
- You want to confirm it appears in SD Card Files first.

### Imported Jobs → Upload + Run

Uploads a local imported job to the Ray5 SD card and starts it.

Use this when:

- You are ready to run immediately.
- You are supervising the laser.
- You have already verified the file.

This can arm job-mode timelapse if timelapse is enabled.

### SD Card Files → Upload to SD

Uploads a file directly to the Ray5 SD card from the SD Card Files card.

Use this when:

- You already have a finished G-code file.
- You do not need to stage it in Imported Jobs.
- You want to quickly place it on the SD card.

### SD Card Files → Start

Starts a file already stored on the Ray5 SD card.

Use this when:

- The file already exists on the Ray5.
- The SD Card Files list is refreshed.
- You have confirmed the correct file is selected.

---

## Imported Jobs vs SD Card Files

Ray5 Pilot separates local files from Ray5 SD card files.

```text
Imported Jobs = local Ray5 Pilot job staging
SD Card Files = files stored on the Ray5 SD card
```

Common workflow:

```text
Laser software
→ export G-code
→ Imported Jobs
→ Upload to SD
→ SD Card Files
→ Start
```

or:

```text
Laser software
→ export G-code
→ Imported Jobs
→ Upload + Run
```

---

## Watched Folder Upload Workflow

The watched folder is useful when exporting from laser software.

Workflow:

```text
Laser software
→ save/export G-code to watched folder
→ Ray5 Pilot auto-imports it
→ Imported Jobs
→ Frame / Upload / Upload + Run
```

This avoids manually browsing for files every time.

Settings location:

```text
Settings → Imported Jobs
```

Common watched folder:

```text
watched_gcode
```

---

## Supported File Extensions

Ray5 Pilot commonly supports laser G-code file extensions such as:

```text
.gcode
.gc
.nc
```

The allowed list is configured in:

```text
Settings → Imported Jobs → Extensions comma list
```

Example:

```text
.gcode,.nc,.gc
```

Only use extensions your Ray5 workflow supports.

---

## Preserve Original File Content

Setting location:

```text
Settings → Upload → Preserve original file content
```

Recommended:

```text
Enabled
```

When enabled, Ray5 Pilot uploads file bytes exactly without rewriting G-code.

This is usually the safest behavior because it preserves what your laser software exported.

---

## Sanitize Uploaded Filenames

Setting location:

```text
Settings → Upload → Sanitize uploaded filenames
```

When enabled, Ray5 Pilot replaces spaces and special characters with safer characters such as underscores.

Example:

```text
My Test File.gcode
```

may become:

```text
My_Test_File.gcode
```

Use this if your Ray5 has trouble with spaces or special characters.

Leave it off if you want uploaded names to match direct SD copies.

---

## Ray5 Screen Filename Limitation

Ray5 Pilot can upload files with long filenames, but the Longer Ray5 touchscreen may not display long filenames clearly.

For files you want to select directly from the Ray5 touchscreen, keep the full filename:

```text
24 characters or less, including the extension
```

This means the extension counts.

Example extension lengths:

```text
.gcode = 6 characters including the dot
.gc    = 3 characters including the dot
.nc    = 3 characters including the dot
```

A screen-friendly filename:

```text
test_grid_390x360.gcode
```

A long filename that may not display well:

```text
large_alignment_grid_390x360_final.gcode
```

Long filenames may still upload and run from Ray5 Pilot, but they can be hard to identify on the Ray5 screen.

---

## Auto-Shorten Long Ray5 Filenames

Setting location:

```text
Settings → Upload → Auto-shorten long Ray5 filenames
```

When enabled, Ray5 Pilot shortens uploaded filenames longer than 24 characters.

Goal:

```text
Full filename <= 24 characters including extension
```

The extension is preserved when possible.

This is useful when:

- You want files to display better on the Ray5 touchscreen.
- You use the Ray5 screen to select files.
- You want fewer filename display problems.

---

## Existing Confirmation Popups

Ray5 Pilot includes upload confirmation prompts for actions such as:

- Imported Files Upload
- Imported Upload + Run
- SD Files Upload

Filename warnings/auto-rename notices should appear in those existing confirmation flows, not as unrelated extra popups.

This helps keep the workflow clear:

```text
You are about to upload/run this file.
Filename may be shortened for Ray5 screen compatibility.
Continue?
```

---

## Screen-Compatible Rewrite

Setting location:

```text
Settings → Upload → Screen-compatible rewrite (optional)
```

This is optional and can change file contents.

Leave it off unless troubleshooting.

Normal users should usually rely on:

```text
Preserve original file content
Auto-shorten long Ray5 filenames
Sanitize uploaded filenames if needed
```

---

## Convert M4 to M3

Setting location:

```text
Settings → Upload → Convert M4 to M3
```

This optional conversion changes laser command mode.

Leave it off unless your firmware specifically needs it.

### M3 vs M4 Note

Common behavior:

```text
M3 = constant laser mode
M4 = dynamic laser mode
M5 = laser off
```

Your G-code generator and firmware behavior matter. Do not change M4/M3 handling unless you understand why.

---

## Force Extension

Setting location:

```text
Settings → Upload → Force extension
```

Blank is recommended.

Use this only if your Ray5 requires a specific extension.

For most users, keep it blank and export the correct file extension from laser software.

---

## Normalize Line Endings

Setting location:

```text
Settings → Upload → Normalize line endings
```

This can normalize line endings in uploaded files.

Usually this is safe, but if you are troubleshooting file differences, consider preserving original content.

---

## G-code Safety Scanner

Ray5 Pilot includes a G-code safety scanner.

Settings location:

```text
Settings → Upload → G-code Safety Scanner
```

### Reject 3D-printer G-code

Recommended:

```text
Enabled
```

Blocks common 3D-printer slicer files before import/upload/run.

Commands that can indicate 3D-printer G-code:

```text
M104
M109
M140
M190
G1 E...
```

### Bounds parsing and coordinate offsets

Ray5 Pilot's job-bounds parser understands common laser coordinate behavior including:

```text
G90
G91
G92 X... Y...
G92
G92.1
```

Current parser behavior includes:

- `G92 X/Y` remaps work coordinates without counting as motion.
- Bare `G92` is treated as a non-motion coordinate reset for tracked axes.
- `G92.1` clears the temporary G92 offset.
- Laser-on motion bounds include both the segment start point and destination point.

This helps prevent under-counted bounds when laser software resets the work coordinate system before cutting or engraving.

### G-code safety scan lines

Controls how many lines Ray5 Pilot scans for unsafe printer-only commands.

Example:

```text
5000
```

### Allow unknown G-code

Allows files that are not clearly printer G-code.

Keep enabled for simple laser files that may not include a lot of metadata.

---

## Upload + Run Safety

Upload + Run starts the job after upload.

Before using Upload + Run:

- Confirm the file is correct.
- Confirm the material position.
- Confirm Ray5 state is safe.
- Confirm the laser is supervised.
- Confirm Stop Job is available.
- Consider using Frame first.

Upload + Run can arm job-mode timelapse when timelapse is enabled.

---

## Filename Best Practices

Use clear, short filenames.

Recommended:

```text
grid_390x360.gcode
focus_test_01.nc
logo_test.gc
```

Avoid:

```text
this_is_the_final_final_revised_alignment_grid_for_ray5_390x360.gcode
```

Good filenames are:

- short
- unique
- descriptive
- no private info
- no unusual characters
- 24 characters or less if using the Ray5 screen

---

## Recommended Upload Workflow

For most users:

1. Export laser G-code from your laser software.
2. Use a short filename.
3. Save to the watched folder or import manually.
4. Confirm it appears in Imported Jobs.
5. Use Frame if possible.
6. Use Upload or Upload + Run.
7. Monitor the job.

Recommended pattern:

```text
Design
→ Export G-code
→ Imported Jobs
→ Frame
→ Upload or Upload + Run
```

---

## Troubleshooting

### File Upload Fails

Check:

- Ray5 is powered on.
- Ray5 HTTP reachable is Yes.
- PAGEID captured is Yes.
- SD card inserted.
- File extension supported.
- File is not locked by another program.
- File is laser G-code.
- Filename is not too unusual.

### File Uploads but Does Not Show on SD List

Try:

- Refresh SD Card Files.
- Wait a few seconds.
- Check if filename was shortened.
- Check the Ray5 screen.
- Use a shorter filename.
- Power-cycle the Ray5 if SD listing is stale.

### Wrong File Is Selected on Ray5 Screen

Possible cause:

- Long filenames are truncated on the screen.
- Similar filenames look the same.
- Multiple test files are present.

Fix:

- Use shorter unique filenames.
- Enable auto-shortening.
- Delete old duplicate files.

### File Is Rejected

Check for 3D-printer commands or metadata.

Re-export from laser software as laser G-code.

### Upload + Run Uploads but Does Not Start

Check:

- Ray5 state is safe.
- SD file list works.
- File exists on SD.
- PAGEID captured.
- Start actions are supported.
- Try Upload only, refresh SD, then start from SD Card Files.

---

## Summary

Ray5 Pilot upload tools help move laser G-code from your computer to the Ray5 SD card.

Best practices:

```text
Use laser G-code
Keep filenames short
Preserve original file content
Use auto-shortening for Ray5 screen compatibility
Frame before running
Use Upload only when testing
Use Upload + Run only when ready
Supervise every job
```
