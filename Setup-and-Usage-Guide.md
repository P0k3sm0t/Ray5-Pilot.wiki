# Ray5 Pilot Setup and Usage Guide

This guide explains how to install, configure, start, and use Ray5 Pilot.

Ray5 Pilot is a local web controller for Longer Ray5 laser engravers using the ESP3D-style HTTP/WebSocket interface. It provides dashboard controls, SD file management, camera overlay tools, timelapse support, firmware settings, and workflow helpers for compatible laser software.

## Important Safety Notice

## Firmware Settings Note

Use Firmware Settings to read, back up, and edit Ray5/GRBL controller firmware `$` settings.

Firmware Settings was previously labeled Machine Settings. The user-facing name was changed to avoid confusion with Ray5 Pilot's normal Settings page.

## v1.1.2 First-Run Notes

After setup, review these safety/reliability features:

- communication-loss safety lockout in the Status card
- SD Card Files auto-refresh pause during active/busy states
- Timelapse final frame delay in Settings → Timelapse
- Pause/Resume real-time command behavior in Manual Controls
- Video / Camera pop-out and stream lifecycle behavior

Before running a real job, test with a small safe file and verify Stop Job, Pause/Resume, camera capture, and timelapse behavior on your hardware.

Ray5 Pilot controls a laser engraver. Always supervise laser operation.

Before running a job:

- Use proper laser eye protection.
- Use an enclosure when possible.
- Keep air assist and ventilation working.
- Keep fire safety equipment nearby.
- Verify your G-code before running.
- Test machine-control features carefully on your own hardware.
- Do not expose Ray5 Pilot to the internet.

Changing firmware settings can affect motion limits, homing, acceleration, travel, and laser behavior. Back up your settings first and change only values you understand.

---

## Requirements

### Hardware

- Longer Ray5 laser engraver
- Ray5 connected to your local network
- Windows PC running Ray5 Pilot
- Optional IP camera for live view, overlay alignment, snapshots, and timelapse

### Software

- Python installed on Windows
- Ray5 Pilot project files
- Python requirements installed from `requirements.txt`

---

## Download or Clone Ray5 Pilot

Download or clone the Ray5 Pilot repository to your computer.

Example folder:

```text
C:\Users\YourName\Documents\GitHub\Ray5-Pilot
```

Keep the Ray5 Pilot files together in one folder.

---

## Install Python Requirements

Open Command Prompt or PowerShell inside the Ray5 Pilot folder.

Check Python:

```cmd
python --version
```

Check pip:

```cmd
python -m pip --version
```

Install requirements:

```cmd
python -m pip install -r requirements.txt
```

If pip is missing, run:

```cmd
python -m ensurepip --upgrade
python -m pip install --upgrade pip
```

---

## Start Ray5 Pilot

### Option 1: Start with the BAT file

If included, run:

```cmd
Start_Ray5_Pilot.bat
```

Leave the console window open while using Ray5 Pilot.

### Option 2: Start manually

From inside the Ray5 Pilot folder, run:

```cmd
python app.py
```

Then open:

```text
http://127.0.0.1:5050
```

### Option 3: Use the optional Windows launcher

If you have `Ray5 Pilot.exe`, keep it in the main Ray5 Pilot folder next to `app.py`.

Double-click:

```text
Ray5 Pilot.exe
```

The launcher starts `app.py`, keeps a console window open for logs, and opens your browser to:

```text
http://127.0.0.1:5050
```

`Ray5 Pilot.exe` is a launcher, not a standalone installer. Python and the project dependencies are still required.

To create a desktop shortcut:

1. Right-click `Ray5 Pilot.exe`.
2. Choose **Show more options** if needed.
3. Choose **Send to > Desktop (create shortcut)**.
4. Use the shortcut to start Ray5 Pilot.

---

## First-Time Configuration

Open Ray5 Pilot in your browser:

```text
http://127.0.0.1:5050
```

Then open the **Settings** page.

### Ray5 Network Settings

Set your Ray5 connection information.

Typical values:

```text
Ray5 Host/IP: your Ray5 IP address
Ray5 HTTP Port: 8848
Ray5 WebSocket Port: 8849
```

Example:

```text
Ray5 Host/IP: 192.168.1.50
HTTP Port: 8848
WebSocket Port: 8849
```

Save settings and restart Ray5 Pilot if needed.

### Camera Settings

Ray5 Pilot can use an optional camera for:

- Live preview
- Snapshots
- Overlay calibration
- Timelapse frames

RTSP example:

```text
rtsp://USERNAME:PASSWORD@CAMERA_IP:554/stream1
```

HTTP/MJPEG examples:

```text
http://CAMERA_IP/video
http://USERNAME:PASSWORD@CAMERA_IP:8080/video
```

Do not use the camera’s normal browser login page. Ray5 Pilot needs the direct stream or snapshot URL.

After entering the camera URL, use **Test Camera**.

---

## Dashboard Overview

The Dashboard is the main control page.

It includes:

- Timelapse controls
- Status and System Check
- Video / Camera card
- Manual Controls
- Imported Jobs
- SD Card Files
- Live Console

### Status and System Check

The Status card shows live machine information when available.

Common fields:

- State
- PageID
- X / Y position
- WCO
- Feed
- Laser
- Alarm
- Job
- Connection
- Source
- Coordinate source
- Last update

The System Check section shows whether key parts are working:

- Ray5 host configured
- Ray5 HTTP reachable
- Ray5 WebSocket reachable
- PAGEID captured
- SD card list working
- Camera URL configured
- Camera test passed

If the Ray5 is off or unreachable, Ray5-specific checks should show offline or unavailable. Camera checks may still show working if the camera is separate from the Ray5.

---

## Manual Controls

The Manual Controls card allows jogging and preset movement.

The jog pad includes:

```text
↖     Y+     ↗
X-  Center  X+
↙     Y-     ↘
```

### Jogging

Set:

- Step size
- Feedrate

Then click a direction button.

Diagonal jog buttons move X and Y together in one command.

### Center

The **Center** button moves the laser head to the configured center of the bed/work area.

Example:

```text
390 mm x 360 mm work area
Center = X195 Y180
```

### Home

The **Home** button runs the configured Home All behavior.

### Go To Preset

The **Go To Preset** button moves to the configured preset X/Y location.

---

## Imported Jobs

Imported Jobs are files stored locally in Ray5 Pilot.

You can:

- Import G-code files
- Select individual files
- Select all files
- Delete selected files
- Frame a job
- Upload to SD
- Upload + Run

Ray5 Pilot includes a 3D-printer G-code safety scanner to help reject obvious 3D-printer slicer files before upload or run.

Always verify files yourself before running a laser job.

---

## SD Card Files

The SD Card Files card shows files available on the Ray5 SD card.

You can:

- Refresh the SD file list
- Select files
- Delete selected files
- Upload files to SD
- Start a file from SD

If Ray5 Pilot starts before the laser is powered on, the SD Card Files list can automatically update after the Ray5 comes online.

---

## Filename Length Note

Ray5 Pilot can upload files with long filenames, but the Longer Ray5 touchscreen may not display long filenames clearly.

If you want to select and run a file directly from the Ray5 screen, keep the full filename:

```text
24 characters or less, including the extension
```

Ray5 Pilot includes an Upload setting to automatically shorten long filenames.

When enabled, uploaded filenames longer than 24 characters are shortened to 24 characters or less while preserving the extension when possible.

Example:

```text
test_grid_390x360.gcode
```

Long filename example:

```text
large_alignment_grid_390x360_final.gcode
```

This may upload successfully, but may not display clearly on the Ray5 screen.

---

## Timelapse

Ray5 Pilot supports timelapse capture.

Timelapse can be:

- Started manually
- Stopped manually
- Automatically armed from Imported Upload + Run
- Automatically armed from SD Card Start

When enabled, job-mode timelapse follows Ray5 state:

```text
Run  → start/resume capture
Hold → pause capture
Idle → stop and save
```

Timelapse image source options may include:

- Raw camera frame
- Processed/corrected overlay-style frame

Timelapse frames are saved separately from normal overlay snapshot files so they do not disturb:

```text
camera_captures/latest.jpg
camera_captures/latest_raw.jpg
```

If `ffmpeg` is available, Ray5 Pilot can build an MP4 timelapse. If not, frames are preserved.

---

## Camera Overlay

The camera overlay system helps align the camera view to the work area.

Common files:

```text
latest_raw.jpg
latest.jpg
```

Meaning:

```text
latest_raw.jpg = raw camera snapshot
latest.jpg     = processed/corrected overlay image
```

Use the Camera Overlay guide for detailed calibration and adjustment steps:

[Camera Overlay Configuration and Setup Guide](https://github.com/P0k3sm0t/Ray5-Pilot/wiki/Camera-overlay-configuration-and-setup-guide)

---

## Firmware Settings

The Firmware Settings page lets you read and edit Ray5/GRBL controller settings.

It can:

- Read settings with `$$`
- Display settings in a table
- Show setting descriptions and units
- Download a raw settings backup
- Save only changed settings
- Validate `$number=value` commands before sending

Always click **Download Backup** before making changes.

Do not change firmware settings unless you understand what they do.

Examples:

```text
$30  Maximum laser value
$32  Laser mode
$100 X steps/mm
$101 Y steps/mm
$110 X max rate
$130 X max travel
$131 Y max travel
```

Changing these values can affect motion, limits, homing, acceleration, travel, and laser behavior.

---

## Live Console

The Live Console shows Ray5 Pilot log output and command responses.

It can be useful for:

- Debugging connection issues
- Watching command responses
- Checking camera and status behavior
- Verifying SD card operations

Use caution when sending manual commands.

---

## Stopping Ray5 Pilot

To stop Ray5 Pilot:

1. Click inside the console window.
2. Press:

```cmd
CTRL + C
```

Leave the browser open or close it after the server stops.

---

## Troubleshooting

### Ray5 does not connect

Check:

- Ray5 is powered on
- Ray5 is connected to the same network
- IP address is correct
- HTTP port is correct, usually `8848`
- WebSocket port is correct, usually `8849`

### SD files do not show

Try:

- Power on the Ray5
- Wait for System Check to update
- Click Refresh SD Files
- Confirm the Ray5 SD card is inserted and readable

### Camera does not show

Check:

- Camera URL is the direct stream URL
- RTSP or HTTP/MJPEG stream works outside Ray5 Pilot
- Username/password are correct
- Camera is on the same network
- Test Camera succeeds

### Overlay does not align

Check:

- Calibration points were placed accurately
- Work area size is correct
- Source X/Y offsets are adjusted gradually
- Scale is tuned carefully
- You are using `latest.jpg`, not `latest_raw.jpg`, for processed overlay reference

### Firmware Settings do not load

Some Ray5/ESP3D responses may arrive asynchronously. Wait a few seconds after clicking Refresh.

If settings still do not load, check the raw `$$` output block on the Firmware Settings page.

---

## Recommended First Test

After setup:

1. Start Ray5 Pilot.
2. Confirm System Check is mostly Yes.
3. Confirm Ray5 status shows Online.
4. Refresh SD Card Files.
5. Test camera if configured.
6. Jog with a small step, such as 1 mm or 5 mm.
7. Test Stop/Abort behavior with a safe test job.
8. Import a simple known-good laser G-code file.
9. Frame the job before running.
10. Supervise the full job.
