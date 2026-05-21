# Imported Jobs and Watched Folder Guide

Imported Jobs let Ray5 Pilot manage G-code files before sending them to the Ray5 SD card.

The watched folder workflow allows compatible laser software to save G-code into a folder that Ray5 Pilot monitors and imports automatically.

---

## What Imported Jobs Can Do

Imported Jobs supports:

- Importing G-code files
- Watching a folder for new G-code
- Framing an imported job
- Uploading to the Ray5 SD card
- Uploading and running
- Deleting imported jobs
- Rejecting unsafe or incompatible files

---

## Watched Folder Workflow

1. Configure a watched folder in Settings.
2. In your laser software, export/save G-code to that folder.
3. Ray5 Pilot detects the file.
4. The job appears in Imported Jobs.
5. Use Frame, Upload, or Upload + Run.

This is useful when software can save G-code but cannot directly talk to the Ray5 network workflow.

---

## Safety Scanner

Ray5 Pilot includes a G-code safety scanner intended to reject clearly incompatible files, especially 3D-printer style G-code.

It may reject files with commands or patterns that are unsafe for laser use.

Always review job origin and settings before running.

---

## Frame

Frame uses the job outline or motion information to help verify placement.

Use framing with the laser off or at safe/low-power framing settings.

---

## Upload

Upload sends the file to the Ray5 SD card without starting it.

Use this when you want to start from the Ray5 screen or verify the file first.

---

## Upload + Run

Upload + Run sends the file to the Ray5 SD card and starts it.

Use only after verifying:

- Material placement
- Focus
- Air assist
- Fire safety
- Correct job settings
- Correct work origin

---

## Filename Compatibility

Ray5 Pilot can shorten long filenames when enabled. This helps avoid Ray5/SD naming issues.

See:

- [Upload and Filename Compatibility Guide](Upload-and-Filename-Compatibility-Guide)
