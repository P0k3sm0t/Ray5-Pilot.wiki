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

The launcher's browser URL is fixed at 5050 and can open before Flask is ready. Wait for startup, then reload. If the Web UI port changed, open that port manually. Do not close a working Pilot just to run an isolated test on its port.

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

Disable Video stops preview, not snapshots. Without a fresh cached frame, capture needs the configured fallback. ffmpeg must be on PATH for ffmpeg capture; pip requirements do not install that executable. Close unused viewers if the camera has too many connections.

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

Manual timelapse start requires fresh online **Run** status and is rejected while Idle. Ensure ffmpeg is available for MP4 creation and wait for background save/build before closing Pilot. Timelapse frames do not overwrite overlay snapshots.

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
