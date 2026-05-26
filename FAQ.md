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

## What does Test Fire do?

Test Fire sends a low-power/timed laser command, waits for the configured duration, then sends laser off. It still emits laser light and must be treated as dangerous.

## Why is my camera unavailable?

Check the camera URL in Settings, then use Test Camera. Also confirm the camera stream opens outside Ray5 Pilot.

## What is Open Latest vs Open Raw?

**Open Latest** opens the processed overlay snapshot.

**Open Raw** opens the unprocessed camera frame.

## Why can live video work but snapshot or timelapse fail?

Live preview, manual snapshot, and timelapse can use different capture paths depending on what is available. Newer Ray5 Pilot versions try to use the latest live preview frame first for snapshots and timelapse. If no fresh live frame is available, Ray5 Pilot falls back to the configured camera capture method, such as HTTP snapshot, ffmpeg, or OpenCV.

## Why is my overlay not lining up?

Recalibrate the camera overlay first. If shape/scale are correct but the burn is slightly shifted, use Camera Overlay Alignment in Settings.

## Why did timelapse wait after the job ended?

The final frame delay captures one last frame after the laser head parks. Set it to 0 if you do not want the delay.

## Why was my G-code rejected?

Ray5 Pilot may detect signs of 3D-printer slicer G-code, such as hotend/bed temperature commands or extrusion moves. Export GRBL laser G-code instead.

## Should I run jobs live or from SD?

For most jobs, use SD upload/start. SD running is usually smoother and avoids network streaming jitter.

## Can I use the emulator?

Yes, for testing without hardware. The Ray5 Emulator is on GitHub here:

```text
https://github.com/P0k3sm0t/ray5-emulator
```

Do not treat emulator success as a final safety test. Always verify on real hardware before release.
