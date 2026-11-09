# SD Card Files

The SD Card Files card lists files already on the Ray5 SD card. Open **Jobs & SD Files > Ray5 SD Files**, or switch to that tab below the camera in Workspace. It uses a compact table with file metadata and inline actions, not the local Imported Jobs source.

**V2.0.0:** SD Frame reads the actual selected SD file. Start/Delete keep their existing behavior.

## How to use

1. Make sure the Status card shows the Ray5 is reachable.
2. Click **Refresh** on the SD Card Files card.
3. Select the file you want.
4. Use the available action.

## Actions

| Action | Use |
|---|---|
| Refresh | Reload the SD file list |
| Start | Start the selected file from the Ray5 SD card |
| Frame | Read the actual SD file and send a generated laser-off boundary rectangle |
| Delete | Delete a file from the SD card if enabled |

Frame is offered for eligible `.gc`, `.gcode`, and `.nc` file rows, not folders/system entries. Its availability depends on live status and a successful file read. The internal download used for Frame is not a separate Download button or graphical job preview.

**Upload to SD** uploads a chosen file without starting it. **Start** uses the exact machine filename/path and the configured run mode (ESP220 by default), not a watched/imported path. Preserve filename case and refresh after uploads/renames. Firmware busy/open-file errors are displayed instead of being treated as success merely because HTTP returned 200.

Selection and Delete Selected operate on SD storage, not your local exported design. Confirm deletion carefully; it is not a local imported-copy deletion.

## Frame an SD file (V2.0.0)

1. Confirm the machine is online and **Idle**, with the bed and travel path safe.
2. Refresh SD Files and find the intended file. The row's Frame action uses that exact SD filename/path, not a hidden selection or local imported job.
3. Click **Frame** and confirm the movement prompt. The laser remains off.
4. Pilot retrieves the G-code, validates it, and calculates bounds using the existing frame planner. The configured margin/feed and machine workspace limits apply.
5. Watch the laser-off rectangle until the machine returns to Idle. Choose **Start** separately only when ready to engrave.

### Actual SD contents are required

Pilot tries the native `GET /SD/<exact-path>` download first. Some Ray5 firmware returns an HTML "Unknown page" with HTTP 200 instead of G-code. On that response or another unavailable download, Pilot tries the read-only `[ESP221]/<exact-path>` command through `/command?plain=...` with URL-encoded query parameters. This displays the SD file; **it does not run it**. `[ESP220]` is the separate run command and is never used to frame.

Both methods preserve filename case and directories from a fresh listing. Pilot does not frame from a filename match, stale local export, or guessed bounds. A failed, interrupted, oversized, or unrecognizable read cannot produce a frame. If both read paths are unavailable, fix the SD/API issue or explicitly use a separately imported original file through [Jobs and Uploads](Jobs-and-Uploads); that is not an automatic fallback.

### Safety and limits

- A live WebSocket Idle report no more than five seconds old is required before the read and again before sending motion. Offline/stale, Alarm, Run, Hold, or Home states block framing.
- Active transfers, laser tests, updates, and communication-loss safety lockout also block the request. Parallel SD Frame requests are rejected.
- The generated path begins/ends with `M5`. Original `M3`/`M4`/power commands are never executed, and Frame neither uploads nor starts the source file.
- G-code safety checks, finite bounds/feed/margin checks, configured download/analysis limits, and workspace validation apply. Keep **Settings > Motion & Framing** accurate; arbitrary macros/transforms are not fully interpreted.
- **Frame sent** means accepted commands, not completed travel. Wait for Idle and supervise the head. **Stop Job** remains available and cancels unsent batch moves; it cannot retract already accepted motion or replace a physical emergency stop.

After an unsupported read disables that file's Frame button, use **Refresh** to retry after correcting the problem. Do not bypass the successful-read requirement. A supervised hardware test read real SD contents and completed a 94 x 94 mm frame at feed 700 with power reported zero and a final Idle state; other firmware/files still require verification.

## Auto-refresh behavior

Ray5 Pilot may pause SD auto-refresh while the machine is busy, uploading, running, holding, jogging, in door state, or in communication-loss safety lockout.

This is intentional. It avoids hammering the Ray5 SD API while the controller is busy.

## When to use SD Start

Use SD Start when the file is already on the Ray5 SD card and you want the Ray5 to run it directly.

This is usually smoother than live streaming large jobs.

## Troubleshooting

| Problem | Check |
|---|---|
| SD list is blank | Ray5 reachable, SD inserted, SD API working |
| SD refresh pauses | Machine may be busy or in safety lockout |
| Start button disabled | Start actions may be disabled in Settings |
| Delete missing | Delete actions may be disabled in Settings |
| File name looks shortened | Auto-shorten upload option may be enabled |
| Frame is missing | Restart Pilot with V2.0.0 or later, refresh the browser/list, and use an eligible G-code row; folders/unsupported files do not get Frame |
| Frame is disabled | Wait for fresh live Idle status; check pending manual actions, lockout, or a previous file-read failure |
| HTTP 200 returns HTML | Pilot tries `[ESP221]` read-only retrieval; HTTP success alone is not G-code |
| SD read unavailable | Neither read path returned usable contents; no frame motion is sent. Refresh after fixing the problem |
| File exceeds analysis limit or bounds are invalid | Review the reported error and configured limits; do not frame from a partial download or guessed boundary |
| File exists on screen but not in Ray5 Pilot | Click Refresh after Ray5 is idle |
