# Troubleshooting

Use this page when something is not working and you need a quick path to the likely cause.

## App will not start

Start with the launcher or manual Python command for your operating system.

Windows manual launch:

```cmd
python app.py
```

Linux/macOS manual launch:

```bash
python3 app.py
```

Read the console error. Install requirements if needed:

```bash
python -m pip install -r requirements.txt
```

Check whether another copy is already using the same port.

Use the interpreter that runs Pilot. The current Windows EXE calls the BAT to create/activate `.venv` and install requirements. For an older EXE with `No module named 'cv2'`, use the BAT from the complete extracted folder or:

```powershell
.venv/Scripts/python.exe -m pip install -r requirements.txt
.venv/Scripts/python.exe app.py
```

Create `.venv` with `python -m venv .venv` first if missing. The EXE does not install Python itself. Installing packages into another global interpreter does not fix this environment.

V2.0.0 opens the configured browser address once the server is ready. Check `web_ui.open_browser_on_start` if no tab opens; if the OS cannot launch a browser, open that port manually. Repeat launches use cached dependency checks, but a changed/broken environment still needs repair. Do not close a working Pilot just to run an isolated test on its port.

If the Linux/macOS launcher says `Permission denied`, run:

```bash
chmod +x start-ray5-pilot.sh
./start-ray5-pilot.sh
```

If Linux reports that pip or ensurepip is missing inside `.venv`, install venv support, remove the broken `.venv`, and run again:

```bash
sudo apt update
sudo apt install python3-venv python3-pip
rm -rf .venv
./start-ray5-pilot.sh
```

## Dashboard opens but Ray5 is offline

Check:

- Ray5 is powered on.
- Ray5 IP is correct in Settings.
- Computer and Ray5 are on the same network.
- Ray5 native ESP32 page opens in a browser.
- WebSocket settings are correct.

Known live status values:

```text
Port: 8849
Path: /
Subprotocol: arduino
```

## SD files do not show

Check:

- Status card says Ray5 HTTP reachable.
- Ray5 is idle.
- SD card is inserted and readable by the Ray5.
- SD auto-refresh is not paused due to busy state or safety lockout.
- SD file actions are enabled in Settings if needed.

## SD Frame is missing or unavailable (V2.0.0 feature)

SD-file framing requires V2.0.0 or later. After installing changed app files, restart Pilot, refresh the browser, and refresh **Ray5 SD Files**. Eligible `.gc`, `.gcode`, and `.nc` rows show Frame; protected folders and unsupported files do not.

Frame requires a live WebSocket **Idle** report within five seconds and is blocked while offline/stale, alarmed, running/held/homing, locked out, or busy with a laser test/update/transfer. A disabled button is not evidence of a broken click handler. Read the status/error first.

An SD listing is not a download. Pilot tries `/SD/<exact-path>` first, then read-only `[ESP221]/<exact-path>` through `/command?plain=...` if the native read is unavailable. HTTP 200 with HTML is rejected, not parsed as G-code. `[ESP221]` reads contents; `[ESP220]` runs a job and is not used for framing.

If neither read returns usable G-code, no frame motion is sent. There is no automatic local-copy or filename-match fallback. Fix the read error, then **Refresh** SD Files to retry a previously unavailable file. Size/time limits, interrupted transfers, safety-scan rejection, missing bounds, and invalid workspace limits also block framing; do not override them with guessed bounds. See [SD Card Files](SD-Card-Files).

**Frame sent** means the generated laser-off commands were accepted. Keep watching until Idle returns. Stop can cancel unsent moves, not retract moves already accepted by firmware. It does not replace a physical emergency stop.

## Upload fails

Check:

- Ray5 SD card is installed.
- Ray5 is not busy.
- Filename is not too long or strange.
- Upload settings are not rewriting in a way the firmware dislikes.
- Try preserve original file content.

## File rejected as 3D-printer G-code

Open the file and check for commands such as:

```text
M104
M109
M140
M190
G1 E...
```

Those are common 3D-printer commands. Export laser G-code instead.

## Frame is wrong

Check:

- G-code origin in design software.
- Workspace min/max in Settings.
- File bounds shown by Ray5 Pilot.
- Whether the file uses unusual `G92` coordinate changes.

## Manual controls do not move

Check:

- Status card state.
- Alarm state.
- Connection state.
- Unlock/Clear Alarm if appropriate.
- Jog step/feed values.

Read the backend error before assuming a JavaScript failure. With laser-off-before-move enabled, a failed `M5` blocks the jog. Invalid/nonfinite numbers and feeds are rejected. Alarm/communication lockout are machine/safety states, not broken button bindings. Unlock only after confirming safe travel.

## Stop reports an error or leaves Alarm

Stop normally sends `M5` then Ctrl-X. Some Ray5 firmware returns HTTP 200 plus bare `Error` for an accepted reset; the current Stop path handles only that narrow quirk. HTTP errors, timeouts, prefixed firmware errors and `M5` failures remain failures. Inspect the physical machine first; soft reset may need Unlock/Home afterward. Stop cancels unsent batch commands, but cannot undo accepted motion or replace a physical emergency stop.

## Air Off appears to need two clicks

Update to V2.0.0 and restart Pilot. Older status tracking could restore On from a cached pre-M9 report and ignore the later status with no accessory field. Pilot now ignores older reports and recognizes fresh all-accessories-off after support has been observed. The hardware test confirmed a single M9 removed `A:F`; no duplicate M9 workaround was added. If the physical pump stays on despite a fresh Off report, inspect the relay/firmware/electrical setup safely rather than assuming the display proves pump state.

## GRBL read is incomplete

Use **GRBL > Read from Ray5** while idle and inspect Diagnostics. The collector requires a trailing acknowledgement, settled payload, core settings and the last complete same-device key set. It retries once; an incomplete read fails rather than producing a partial successful backup. Do not change firmware values, reset or home merely to repair a read timeout.

## ESP32 `?` says Unknown/offline

An HTTP acknowledgement is not a fresh controller status. The ESP32 Advanced Tools query collects a new live report. Check Device Overview's status age and WebSocket/PAGEID details. Missing/stale data must not show an old Idle state. ESP32 info/EEPROM and GRBL live status are separate reads.

## Camera does not work

Check:

- Camera URL in Settings.
- Camera stream opens outside Ray5 Pilot.
- Click Test Camera.
- Click Reload Camera.
- Confirm video is enabled.

If live video works but snapshots fail, confirm the app was fully restarted after updates. Newer camera capture uses the live preview frame first when available, then falls back to the configured camera method.

If ffmpeg errors mention authentication, check the RTSP username/password and special characters. Ray5 Pilot keeps the configured URL unchanged and handles fallback encoding at runtime, but the camera must still accept the credentials.

Disable Video stops preview, not snapshots. Without a fresh cached frame, capture needs the configured fallback. In V2.0.1, rerun the launcher if FFmpeg is missing; it installs `imageio-ffmpeg` for supported platforms. System FFmpeg on PATH is an alternative. Close unused viewers if the camera has too many connections.

## Camera pop-out or calibration page problems (V2.0.0 page refresh)

The refreshed camera pages share Pilot's theme and responsive controls. If the old page is cached after changed files are installed, restart Pilot and reload the page. No firmware setting changes are needed for the page styling.

- **Pop-out says unavailable/disabled:** confirm Enable Video and camera connectivity in the Dashboard, then choose **Refresh Stream**. Close unused viewers if the camera cannot handle more connections. The pop-out is view-only; use Dashboard controls for the machine.
- **Timelapse error during pop-out handoff:** V2.0.0 shares the camera reader instead of opening a separate connection per viewer. A successful later frame clears a transient error. Check capture fallback and ffmpeg build errors separately; external camera apps can still consume connections.
- **Close/Esc does not close a manually opened tab:** browser scripts may only close windows they opened. Use the normal browser close control or **Back to Dashboard**.
- **Calibration has no image:** choose **Take Snapshot**, then **Reload Image** if needed. Calibration uses `latest_raw.jpg`, not the corrected `latest.jpg`.
- **Reset seems not to persist:** Reset only clears the current draft. Pick four replacement corners in top-left, top-right, bottom-right, bottom-left order and choose **Save Calibration** to replace saved points.
- **Capture/Save reports an error:** resolve the displayed failure and retry. A failed save is not confirmation that new points were stored. If camera settings could not load, resolve that first.
- **Processed output did not change after Save:** take a new Dashboard snapshot and open Latest; saving points does not regenerate the existing image automatically.

See [Camera Overlay Calibration](Camera-Overlay-Calibration) for the full workflow. Calibration changes local camera processing, not GRBL settings or machine coordinates.

## Snapshots disappeared

Check **Settings > Camera & Alignment > Snapshots & History**. Startup cleanup can remove old/latest JPG/PNG images before optional startup capture. Capture-time pruning protects current outputs, but is separate. `keep_last: 0` means unlimited timestamped history only when history is enabled; it does not disable startup cleanup. Store important images outside the managed folder.

## Overlay is wrong

If it is skewed or warped, redo Camera Overlay Calibration.

If it is the right shape but shifted, use Camera Overlay Alignment.

If it imports at the wrong size in laser software, check final size and DPI.

## Timelapse fails

Check:

- Timelapse enabled in Settings.
- Camera works.
- Snapshot interval is valid.
- Disk folder is writable.
- Recoverable Sessions has frames available.

Manual timelapse start requires fresh online **Run** status and is rejected while Idle. Wait for background save/build before closing Pilot. If Pilot says **No frames captured**, troubleshoot the camera. If it reports an MP4 build error, preserve the session and try **Recover Video** after fixing the error. Manual recovery keeps the original frames. Timelapse frames do not overwrite overlay snapshots.

If the live preview is active, timelapse should be able to use the live frame cache. If timelapse falls back to ffmpeg or OpenCV, check camera URL, RTSP transport, and ffmpeg availability.

## Safety lockout appears

Do not clear immediately. Physically check the Ray5 first.

Clear only after confirming:

- The laser is off.
- The machine is idle or safe.
- The Ray5 screen agrees with what you expect.

## Update fails

Ray5 Pilot only installs trusted GitHub Release ZIP assets with checksum verification. If update fails:

- Try again later.
- Download the release manually.
- Do not install a failed checksum download.
- Start Ray5 Pilot manually if it did not restart.

First inspect `update_logs/update_status.json` and updater logs. Preflight/download failure attempts to restart the unchanged app; copy/dependency failures attempt file rollback. If rollback is incomplete, inspect backups before launching mixed files. File rollback does not undo pip changes, so dependencies may need repair. See [Updates](Updates) before retrying; do not apply a release over unreleased work without a backup.

## What to include in a bug report

Include:

- Ray5 Pilot version.
- What page failed.
- What button/action you clicked.
- Screenshot of the Status card.
- Relevant console log lines.
- Whether the native Ray5 ESP32 page works.
- Do not share private camera URLs, passwords, Wi-Fi details, or full unredacted config files.
