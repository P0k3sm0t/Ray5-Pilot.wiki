# Jobs and Uploads

The Imported Jobs card is for local G-code files that you want Ray5 Pilot to manage before uploading or running.

Find it beneath the camera in Workspace, or in the wider **Jobs & SD Files > Imported Jobs** tab. It is separate from the machine's SD file list. Each row's actions use that imported file, never a hidden SD selection.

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

Configure folders under **Settings > Jobs & Files > Imported Jobs**. Pilot waits for file stability, checks supported extensions/safety, then copies into imported storage. The example enables deleting the watched source after a successful import; turn that option off if you want to keep exported originals. Never use the same directory for watched and imported files.

Unchanged retained files avoid repeated hashing, and unchanged parsed bounds use a bounded metadata-invalidated cache. Modified files are rechecked; these performance changes do not bypass safety validation. Oversize files are rejected/skipped before expensive processing according to configured limits.

## Upload behavior

**Settings > Jobs & Files > Upload** controls whether Pilot preserves original bytes or rewrites/sanitizes the file. Upload is not Upload + Run. A successful upload does not imply the machine accepted a start command; Pilot displays upstream errors, including firmware errors returned with HTTP 200.

Recommended default:

- Preserve original file content: on.
- Screen-compatible rewrite: off unless troubleshooting.
- M4 to M3 conversion: off unless your firmware needs it.
- Auto-shorten long filenames: useful for Ray5 screen readability.

## Safety scanner

The scanner checks for common 3D-printer slicer signs, including hotend/bed temperature commands and extrusion moves.

If a file is rejected, confirm you exported laser G-code and not 3D-printer G-code.

The configured prefix scan is bounded; even one compact extrusion move can reject a file, while comments are ignored. A passed/unknown scan is not proof that the complete program is safe. Review the entire job, origin, material, and machine limits before running.

## Frame bounds and limits

Frame uses the imported job's parsed bounds and configured margin/feed, with laser-off commands by default. Modal XY-only moves and inch conversion are supported; coolant `M9` does not disable laser-state tracking. Bounds still are not a full interpreter for macros, subprograms, work-coordinate transforms, or every arc mode. Read any approximate-bounds warning and verify on the machine before burning. Stop interrupts unsent frame lines; firmware-accepted movement cannot be retracted.

**V2.0.0:** [SD Card Files](SD-Card-Files) also has a Frame action for eligible machine files. It reads actual SD contents using the native download or read-only `[ESP221]`, then uses the shared planner with laser off and workspace validation enforced. It never frames an SD selection from a local filename match. Imported Jobs Frame remains the separate local-file workflow; Upload and Upload + Run are unchanged.

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| File will not import | Unsupported extension or scanner rejection | Use laser G-code and supported extension |
| Upload fails | Ray5 HTTP/SD interface not responding | Check Status card and Ray5 screen |
| Upload + Run fails after upload | Ray5 may reconnect slowly after writing SD | Refresh SD list and verify file appeared |
| Bounds look wrong | G-code uses unusual coordinate setup | Check design software origin and G92 use |
| Frame is outside expected area | Workspace min/max or job bounds are wrong | Check Settings and file origin |
