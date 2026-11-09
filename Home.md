# Ray5 Pilot Wiki

Ray5 Pilot is a local web controller for the Longer Ray5 laser engraver. It connects to the Ray5 ESP3D-style HTTP/WebSocket interface and gives you a dashboard for status, camera overlay, SD files, imports, timelapse, manual controls, live console commands, GRBL settings, ESP32 tools, and updates.

Ray5 Pilot is not a design program. Make your laser file in LightBurn, LaserGRBL, or another GRBL-compatible laser tool, then use Ray5 Pilot to upload, frame, run, monitor, and manage the job.

This wiki describes Ray5 Pilot **V2.0.0**: SD-file framing, shared camera streaming for pop-out/timelapse, refreshed camera tools, cached startup, and audited stability fixes. Older builds and screenshots may differ. See [Updates](Updates) for installation, validation, and recovery limits.

The Dashboard now has Workspace, Jobs & SD Files, Camera & Alignment, Timelapse, and Console & Diagnostics views. Manual Controls sit beside the camera in Workspace, with Connection Status below the controls and job actions below the camera. Stop Job remains available in the top action bar.

The [SD Frame](SD-Card-Files) action retrieves the actual selected machine file before generating a confirmed laser-off rectangle; it cannot use a local filename match. The updated [Live Camera](Video-and-Camera) and [Calibration](Camera-Overlay-Calibration) pages share Pilot's theme and provide clearer status, corner selection, and save/reset guidance.

Ray5 Pilot can be run on Windows, Linux, and macOS when Python and the required packages are available. Windows users can use the BAT/EXE launchers or run manually with Python. Linux/macOS users can use `start-ray5-pilot.sh` or run `python3 app.py` manually. See [Launcher Options](Launcher-Options) for the best startup method for your operating system.

## Start here

1. Read **Getting Started**.
2. Read **Launcher Options** so you know how to start the app.
3. Open **Settings** and configure your Ray5 IP, camera, workspace limits, and safety options.
4. Use **Dashboard** and **Status Card** to confirm the Ray5 is connected before running anything.
5. Use **Jobs and SD Card Files** for file handling.
6. Use **GRBL** only when you need to read or change controller `$` settings.

## Main pages

- [Getting Started](Getting-Started)
- [Launcher Options](Launcher-Options)
- [Dashboard](Dashboard)
- [Status Card](Status-Card)
- [Settings](Settings)
- [Manual Controls](Manual-Controls)
- [Jobs and Uploads](Jobs-and-Uploads)
- [SD Card Files](SD-Card-Files)
- [Video and Camera](Video-and-Camera)
- [Camera Overlay Calibration](Camera-Overlay-Calibration)
- [Timelapse](Timelapse)
- [Live Console](Live-Console)
- [GRBL](GRBL)
- [ESP32 and ESP3D](ESP32-and-ESP3D)
- [Updates](Updates)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)
- [Testing with the Ray5 Emulator](Testing-with-the-Ray5-Emulator)

## Safety first

Ray5 Pilot controls real laser hardware. Always supervise the machine, wear proper eye protection, use ventilation, use air assist when needed, and keep fire safety nearby. Do not expose Ray5 Pilot to the internet. The normal local address is:

```text
http://127.0.0.1:5050
```

Only bind to a LAN address if you understand the risk. Ray5 Pilot is intended as a local single-user tool.

Pilot has no built-in authentication. Network Stop is not a physical emergency stop, and camera monitoring is not a substitute for supervising the laser. Keep local config, camera credentials, captures, logs, and job files out of public repositories.
