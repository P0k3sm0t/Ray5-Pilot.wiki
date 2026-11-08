# FAQ

## What is Ray5 Pilot?

Ray5 Pilot is a local web controller for the Longer Ray5 laser engraver. It provides Dashboard controls, camera overlay tools, timelapse, SD file management, imported jobs, GRBL settings, ESP32 tools, updates, and troubleshooting helpers.

## Is Ray5 Pilot a design program?

No. Use LightBurn, LaserGRBL, or another laser design program to create the file. Use Ray5 Pilot to upload, frame, run, monitor, and manage it.

## What operating systems can run Ray5 Pilot?

Ray5 Pilot can run on Windows, Linux, and macOS when Python and the required packages are installed. Windows users can use the BAT/EXE launchers or run `python app.py`. Linux/macOS users can use `start-ray5-pilot.sh` or run `python3 app.py` manually.

## What is the difference between Settings and GRBL?

**Settings** changes Ray5 Pilot's local `config.json`.

**GRBL** reads and changes controller `$` firmware settings on the Ray5.

**ESP32** reads/changes the Wi-Fi module's firmware/network settings. All three pages have separate responsibilities; navigation and local drafts do not apply device writes.

## Where did the dashboard controls go?

Use Workspace, Jobs & SD Files, Camera & Alignment, Timelapse, or Console & Diagnostics in the sidebar. Workspace puts Manual Controls beside video, Connection Status below them, and job actions below the camera. Stop stays in the top bar; laser-test and video/alignment tools are expandable.

## Does the EXE install Python and everything else?

No. Python must already be on PATH, and the complete extracted project must stay together. The current EXE calls the BAT to create `.venv`, install pip requirements, and run Pilot. ffmpeg is a separate system dependency for ffmpeg capture/MP4 output. An older EXE using global Python may still show missing `cv2`; use the updated BAT/environment. Packaging checks are not a completed clean-PC EXE-install test.

## Why is there no Machine Settings page?

The old Machine Settings wording has been replaced with **GRBL**. The internal route may still use older names for compatibility, but the wiki and navigation should describe it as GRBL.

## Why does the app say Offline?

Most common causes:

- Wrong Ray5 IP in Settings.
- Ray5 is off or not on Wi-Fi.
- Computer and Ray5 are on different networks.
- Ray5 ESP3D page is busy or not responding.
- WebSocket settings are wrong.

## What WebSocket settings should I try?

Known Ray5 live status values are normally:

```text
Port: 8849
Path: /
Subprotocol: arduino
```

## What is communication-loss safety lockout?

It is a conservative safety state. If Ray5 Pilot loses communication while a job may still be active, it blocks some automatic actions until you physically verify the machine is safe and clear the lockout.

## Why did SD auto-refresh pause?

SD refresh pauses during active/busy states, uploads, running jobs, holds, jogs, door state, or communication-loss safety lockout. This protects the Ray5 from extra SD API requests while busy.

## Why does Pause or Resume not show a normal `ok`?

Pause and Resume use GRBL real-time commands. These may not return normal `ok` text even when the controller obeys them.

## Why does Stop leave Alarm?

Default Stop uses `M5` and soft reset, which can leave GRBL locked. Confirm the head/laser are safe before Unlock/Home. Pilot cancels unsent batch moves, but cannot retract accepted motion or guarantee network delivery. Retain a physical emergency stop.

## Why did a GRBL read fail rather than show a few values?

Partial dumps are unsafe backups. Pilot requires a complete settled dump and trailing acknowledgement, retries once, then reports failure with partial raw diagnostics. Read again while idle; do not change firmware settings to fix transport problems.

## What does Test Fire do?

Test Fire sends a low-power/timed laser command, waits for the configured duration, then sends laser off. It still emits laser light and must be treated as dangerous.

## Why is my camera unavailable?

Check the camera URL in Settings, then use Test Camera. Also confirm the camera stream opens outside Ray5 Pilot.

## What is Open Latest vs Open Raw?

**Open Latest** opens the processed overlay snapshot.

**Open Raw** opens the unprocessed camera frame.

## Why can live video work but snapshot or timelapse fail?

Live preview, manual snapshot, and timelapse can use different capture paths depending on what is available. Newer Ray5 Pilot versions try to use the latest live preview frame first for snapshots and timelapse. If no fresh live frame is available, Ray5 Pilot falls back to the configured camera capture method, such as HTTP snapshot, ffmpeg, or OpenCV.

Disabling preview does not disable the camera feature. A working cache does not prove fallback capture works; check camera availability, capture method, and ffmpeg on PATH.

## Why were snapshots removed?

Startup cleanup and capture-time retention are separate. Startup cleanup may remove latest/old images. With history enabled, `keep_last: 0` means unlimited timestamped history, not protection from startup cleanup. Copy important images elsewhere.

## Why will manual timelapse not start while idle?

It requires fresh online Run status and does not start a laser job. Enable/configure timelapse before the job, or begin recording during an already supervised run.

## Why is my overlay not lining up?

Recalibrate the camera overlay first. If shape/scale are correct but the burn is slightly shifted, use Camera Overlay Alignment in Settings.

## Why did timelapse wait after the job ended?

The final frame delay captures one last frame after the laser head parks. Set it to 0 if you do not want the delay.

## Why was my G-code rejected?

Ray5 Pilot may detect signs of 3D-printer slicer G-code, such as hotend/bed temperature commands or extrusion moves. Export GRBL laser G-code instead.

## Should I run jobs live or from SD?

For most jobs, use SD upload/start. SD running is usually smoother and avoids network streaming jitter.

Pilot is the file-based controller, not the separate LightBurn serial/TCP bridge. Export `.gcode`, `.gc`, or `.nc`; Frame uses imported bounds, Upload stores without starting, and Upload + Run starts intentionally. Do not send raw Tibbo/GRBL data to the HTTP/API port.

## Will the updater undo every failure?

Local config/runtime folders are protected, but startup cleanup still applies. File rollback cannot undo pip changes or guarantee recovery from power/disk failure. Updates are blocked during unsafe activity. Back up local changes and see [Updates](Updates).

## Which version do these pages describe?

These pages describe **V1.2.5**, including the organized pages, complete GRBL reads, Stop fixes, and updater/packaging hardening. Older ZIPs may not include these workflows. Check [Updates](Updates) and the release summary before installing.

## Can I use the emulator?

Yes, for testing without hardware. The Ray5 Emulator is on GitHub here:

```text
https://github.com/P0k3sm0t/ray5-emulator
```

Do not treat emulator success as a final safety test. Always verify on real hardware before release.
