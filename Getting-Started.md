# Getting Started

Use this page for first-time setup and the correct order to configure Ray5 Pilot.

## What you need

- A Longer Ray5 connected to your network.
- The Ray5 IP address.
- Ray5 Pilot extracted to a folder.
- Windows, Linux, or macOS.
- Python 3.10 or later on PATH. The Windows EXE is a launcher, not a bundled Python installation.
- Internet access for the launcher's dependency-install step; requirements are installed into the project-local `.venv`.
- On Debian/Ubuntu-based Linux systems, `python3-venv` may be needed before the Linux launcher can create `.venv`.
- Optional: a camera stream URL for overlay and timelapse.

## First start

Start Ray5 Pilot using one of the methods in [Launcher Options](Launcher-Options). Then open:

```text
http://127.0.0.1:5050
```

If this is a fresh install, use the launcher that matches your operating system:

- Windows: `Start_Ray5_Pilot.bat`, `Ray5 Pilot.exe`, or `python app.py`.
- Linux/macOS: `./start-ray5-pilot.sh` or `python3 app.py`.

The web address is the same on all operating systems unless you changed the Web UI port. Keep the complete extracted folder together; do not move the EXE out by itself. The launcher creates `config.json` from the example only when missing.

The top navigation has:

- **Dashboard** — normal control page.
- **Settings** — Ray5 Pilot app settings.
- **GRBL** — Ray5/GRBL controller `$` settings.
- **ESP32** — ESP3D info, EEPROM tools, backups, and command tools.

## First configuration checklist

1. Open **Settings**.
2. Set the Ray5 host/IP.
3. Confirm the Web UI host is local unless you intentionally need LAN access.
4. Set workspace min/max values for the laser bed.
5. Configure camera URL if you use camera overlay or timelapse.
6. Set SD file options.
7. Keep test fire disabled until you are ready to test it safely.
8. Leave WebSocket pings disabled unless troubleshooting network status drops.
9. Leave Active Job Poll Interval at the default unless you need to tune status traffic during long jobs.
10. Click **Save settings**. Restart Pilot if its Web UI host or port changed, then open the configured address manually if necessary.
11. Return to Dashboard and check the Status card.

## Confirm communication

In Workspace, Connection Status is below Manual Controls. Expanded diagnostics show additional reported values. Check:

- State
- X/Y position
- Connection
- System check
- Ray5 HTTP reachable
- Ray5 WebSocket reachable
- SD card list working

If those are not working, go to [Troubleshooting](Troubleshooting) before running a job.

## Basic workflow

1. Create laser G-code in your design software.
2. Import the file into Ray5 Pilot or place it in the watched folder.
3. Review file bounds if available.
4. Upload the file to the Ray5 SD card.
5. Frame the job.
6. Start the job only after the machine is safe.
7. Watch the Status card during the run.

## Recommended first test

Begin with a small laser-off motion/job test, not an engraving. Inspect its G-code: keep `M5`/`S0` and omit laser-on commands. Confirm frame, upload/run, pause/resume, Stop, and safe recovery while physically supervising the machine. A reset may require Unlock/Home afterward. Do not change firmware settings just to test the UI.

For a manual Windows install, create `.venv`, activate it, install `requirements.txt` with that interpreter, then run `python app.py`. See [Launcher Options](Launcher-Options). Do not run two Pilot copies on the same port, and do not copy a personal config into a clean test installation.
