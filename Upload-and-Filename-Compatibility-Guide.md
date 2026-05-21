# Upload and Filename Compatibility Guide

This guide explains how Ray5 Pilot handles SD uploads and filename compatibility.

---

## Why Filename Compatibility Matters

Some Ray5 SD workflows may have trouble with:

- Very long filenames
- Spaces
- Special characters
- Deep paths
- Non-ASCII characters
- Duplicate names

Ray5 Pilot can shorten long filenames when enabled.

---

## Auto-Shorten Long Filenames

When enabled, Ray5 Pilot shortens long names before upload.

This can help avoid controller or SD card limitations.

Keep names clear and simple when possible:

```text
test_square.gc
logo_001.gc
material_grid.gc
```

Avoid names like:

```text
Final customer logo revised maybe use this one really final version.gc
```

---

## Upload Only

Upload Only sends the file to the Ray5 SD card but does not start it.

Use Upload Only when:

- You want to run from the Ray5 screen
- You want to verify the SD file first
- You are testing file transfer
- You want the job stored for later

---

## Upload + Run

Upload + Run sends the file and starts it.

Use only after verifying:

- Correct material
- Correct origin
- Correct power/speed
- Correct focus
- Air assist
- Fire safety

---

## Compressed Files

Some workflows may support `.gc.gz` files and run commands like:

```text
$sd/runzip=/filename.gc.gz
```

Only use compressed workflows if your controller and Ray5 Pilot configuration support them.

---

## Emulator Testing

The Ray5 emulator can accept uploads, list uploaded files, and simulate run/runzip commands.

This is the safest way to test filename and upload behavior.
