# Jobs and Uploads

The Imported Jobs card is for local G-code files that you want Ray5 Pilot to manage before uploading or running.

## Supported file types

Typical laser G-code extensions:

```text
.gcode
.gc
.nc
```

Ray5 Pilot includes a G-code safety scanner to help reject accidental 3D-printer slicer files.

## Import a job

1. Click **Choose File** in Imported Jobs.
2. Select a laser G-code file.
3. Click **Import**.
4. Refresh if needed.
5. Review the job entry.

## Common actions

| Action | What it does |
|---|---|
| Upload | Sends the file to the Ray5 SD card |
| Upload + Run | Uploads the file, verifies it when possible, then starts it |
| Frame | Generates and sends a frame path around detected job bounds |
| Delete | Removes the imported local copy |
| Refresh | Reloads the imported job list |

## Watched folder

If configured in Settings, Ray5 Pilot can watch a folder and automatically import compatible G-code files.

Use this when your design software exports to a fixed folder.

## Upload behavior

Settings > Upload controls whether Ray5 Pilot preserves original file bytes or rewrites/sanitizes the file.

Recommended default:

- Preserve original file content: on.
- Screen-compatible rewrite: off unless troubleshooting.
- M4 to M3 conversion: off unless your firmware needs it.
- Auto-shorten long filenames: useful for Ray5 screen readability.

## Safety scanner

The scanner checks for common 3D-printer slicer signs, including hotend/bed temperature commands and extrusion moves.

If a file is rejected, confirm you exported laser G-code and not 3D-printer G-code.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| File will not import | Unsupported extension or scanner rejection | Use laser G-code and supported extension |
| Upload fails | Ray5 HTTP/SD interface not responding | Check Status card and Ray5 screen |
| Upload + Run fails after upload | Ray5 may reconnect slowly after writing SD | Refresh SD list and verify file appeared |
| Bounds look wrong | G-code uses unusual coordinate setup | Check design software origin and G92 use |
| Frame is outside expected area | Workspace min/max or job bounds are wrong | Check Settings and file origin |
