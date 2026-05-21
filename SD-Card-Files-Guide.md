# SD Card Files Guide

The SD Card Files area displays files on the Ray5 SD card and provides actions such as refresh, start, delete, and upload-related workflows.

---

## What the SD Files Area Does

It can:

- List files from the Ray5 SD card
- Refresh the file list
- Start a file
- Delete a file
- Pause auto-refresh during active/busy states
- Coordinate with Imported Jobs and upload workflows

---

## Auto-Refresh Behavior

Auto-refresh pauses during active or busy machine states. This avoids interfering with job execution or controller communication.

Auto-refresh may also pause during communication-loss safety lockout.

---

## Starting SD Files

Starting an SD file sends a run command such as:

```text
$sd/run=/filename.gc
```

For compressed files:

```text
$sd/runzip=/filename.gc.gz
```

Only start a file after confirming the machine and material are ready.

---

## Delete Files

Delete removes a file from the Ray5 SD card or emulated file store.

Use carefully. Deleted SD files may not be recoverable from the Ray5.

---

## Uploads

Direct upload and Imported Jobs upload both place files on the Ray5 SD card.

See:

- [Imported Jobs and Watched Folder Guide](Imported-Jobs-and-Watched-Folder-Guide)
- [Upload and Filename Compatibility Guide](Upload-and-Filename-Compatibility-Guide)

---

## Emulator Testing

The Ray5 emulator supports mock file lists, uploads, and run commands. This lets you test upload/run behavior without the real laser.
