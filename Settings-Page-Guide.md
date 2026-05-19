# Ray5 Pilot Settings Page Guide

This guide explains the Ray5 Pilot **Settings / Setup** page, what each card is for, where each setting is located, and how to use the settings safely.

The Settings page writes to the local `config.json` file. That file is private/local and should not be uploaded to GitHub.

---

## Settings Page Overview

## Firmware Settings Naming Note

The Firmware Settings page is linked from the top navigation. It was previously labeled Machine Settings.

Firmware Settings reads, backs up, and edits Ray5/GRBL controller firmware `$` settings. Internal routes/files may still use `machine_settings` for compatibility.

## v1.1.2 Settings Notes

New/important v1.1.2 settings behavior:

- Timelapse includes **Final frame delay after job ends (seconds)**.
- SD auto-refresh seconds still controls the interval, but auto-refresh pauses during active/busy states and communication-loss safety lockout.
- Video enable/disable no longer reloads all runtime services.
- Settings validation includes machine min/max checks and safe debug-mode behavior on non-local host bindings.

The Settings page is organized into cards. Each card controls one area of Ray5 Pilot.

Current Settings page cards:

1. Ray5 Network
2. Web UI
3. Camera
4. Camera Processing / Deskew
5. Camera Overlay Alignment
6. Imported Jobs
7. Framing
8. Manual Controls
9. SD Files
10. Timelapse
11. Upload
12. Job Control
13. Status / Live Status
14. Live Console
15. Safety
16. Support

<a href="https://github.com/user-attachments/assets/7b418efe-f541-45b5-8919-627c6f849c7c">
  <img src="https://github.com/user-attachments/assets/7b418efe-f541-45b5-8919-627c6f849c7c" width="420" alt="Ray5 Pilot settings screenshot">
</a>

## Important Safety Notes

Ray5 Pilot controls a laser engraver.

Settings can affect:

- Network access
- Machine movement
- Framing bounds
- File upload behavior
- Stop/abort behavior
- Laser test-fire behavior
- Camera overlay alignment
- Timelapse capture
- Machine status reporting

Always verify settings before running a job.

Do not expose Ray5 Pilot to the internet. The default local host setting `127.0.0.1` is intended for local-only use.

Changing firmware settings or machine limits can affect motion limits, homing, acceleration, travel, and laser behavior. Back up your settings first and change only values you understand.

---

## How to Open the Settings Page

1. Start Ray5 Pilot.
2. Open the web interface:

```text
http://127.0.0.1:5050
```

3. Click **Settings** in the top navigation.

The Settings page title is:

```text
Settings / Setup
```

At the bottom of the page, click:

```text
Save Config
```

to write changes to local `config.json`.

Some settings may require restarting Ray5 Pilot before they fully take effect.

---

# Ray5 Network

## Location

Settings page card:

```text
Ray5 Network
```

## What It Controls

This card controls how Ray5 Pilot connects to the Ray5 ESP32 web interface.

The Ray5 usually uses:

```text
HTTP port: 8848
WebSocket status port: 8849
```

## Settings

### Host

The IP address of your Ray5 on your local network.

Example:

```text
192.168.1.50
```

Use the actual IP shown by your router, Ray5 screen, or network scan.

If this is wrong, Ray5 Pilot cannot send commands, refresh SD files, or read live status.

### Port

The ESP3D HTTP port used by the Ray5.

Common Longer Ray5 value:

```text
8848
```

### Timeout

How long Ray5 Pilot waits for a response before treating the request as failed.

If your network is slow or the Ray5 is slow to respond, a higher timeout may help. If the timeout is too low, requests may fail even when the Ray5 is online.

## When to Change This Card

Change Ray5 Network settings when:

- Your Ray5 IP address changes.
- You move the Ray5 to a different network.
- Ray5 Pilot cannot reach the Ray5.
- You are troubleshooting HTTP connection errors.

---

# Web UI

## Location

Settings page card:

```text
Web UI
```

## What It Controls

This card controls where Ray5 Pilot itself runs on your computer.

## Settings

### Host

Default:

```text
127.0.0.1
```

This means Ray5 Pilot is only available on the same computer that is running it.

If set to:

```text
0.0.0.0
```

other devices on your local network may be able to access the Ray5 Pilot web interface.

## Warning

Do not expose Ray5 Pilot to the internet. Ray5 Pilot controls machine-control endpoints and currently has no built-in authentication.

### Port

Default:

```text
5050
```

This is the browser port for Ray5 Pilot.

Default address:

```text
http://127.0.0.1:5050
```

Change the port only if another app is already using `5050`.

---

# Camera

## Location

Settings page card:

```text
Camera
```

## What It Controls

The Camera card controls optional camera use for:

- Live dashboard view
- Overlay snapshots
- Calibration
- Timelapse frames
- Laser software overlay reference images

Ray5 Pilot can use RTSP, HTTP/MJPEG, or snapshot-style camera URLs depending on your camera.

## Settings

### Enabled

Turns camera features on or off.

Disable this if you do not use a camera.

### Enable dashboard video feed

Controls whether the live camera stream appears on the Dashboard.

When disabled, the Dashboard shows a placeholder overlay image instead of the live feed.

### Stream URL

The direct stream URL for your camera.

RTSP example:

```text
rtsp://USERNAME:PASSWORD@CAMERA_IP:554/stream1
```

HTTP/MJPEG examples:

```text
http://CAMERA_IP/video
http://USERNAME:PASSWORD@CAMERA_IP:8080/video
```

Do not use the camera login page. Ray5 Pilot needs the direct stream URL.

## Privacy Note

If your stream URL includes a username/password, keep `config.json` private.

### Snapshot URL

Optional still-image URL if your camera supports HTTP snapshots.

Use this only if your camera provides a direct still-image endpoint.

### Proxy enabled

Routes camera video through Ray5 Pilot as:

```text
/camera/stream
```

This is useful because the Dashboard can use Ray5 Pilot as the camera proxy.

### Proxy path

Default:

```text
/camera/stream
```

The internal path Ray5 Pilot uses for the proxied camera feed.

### Reconnect seconds

How long Ray5 Pilot waits before retrying a camera connection.

### Capture method

Common value:

```text
ffmpeg
```

`ffmpeg` is recommended for RTSP snapshots.

### Output directory

Default:

```text
camera_captures
```

Folder where Ray5 Pilot saves:

```text
latest.jpg
latest_raw.jpg
```

### Snapshot history filename prefix

Used when Snapshot History is enabled.

Example:

```text
ray5_bed
```

Saved snapshot history files start with this prefix.

This setting does not control SD upload filenames, imported job filenames, or timelapse filenames unless separately wired.

### Save snapshot history

When disabled, snapshots are treated as temporary overlay files and old images are cleaned up.

When enabled, Ray5 Pilot can keep timestamped snapshot history.

### Keep last

How many timestamped captures to keep if snapshot history is enabled.

### Cleanup old snapshots on startup

When enabled, Ray5 Pilot cleans old snapshot files when the app starts.

### Cleanup old snapshots on capture

When enabled, Ray5 Pilot cleans old snapshot files when a new capture is taken.

### Timeout seconds

How long Ray5 Pilot waits for camera capture operations before failing.

---

# Camera Processing / Deskew

## Location

Settings page card:

```text
Camera Processing / Deskew
```

## What It Controls

This card controls how Ray5 Pilot turns the raw camera image into a corrected overlay image for laser software and material alignment.

Main output:

```text
latest.jpg
```

Raw input/reference:

```text
latest_raw.jpg
```

## Settings

### Processed overlay rotation

Rotates `latest.jpg` only.

It does not rotate:

```text
live video
latest_raw.jpg
```

Common options include:

- 0° / None
- 90° CCW
- 180°
- 270° CCW / 90° CW

Use this if the processed overlay image imports sideways or upside down in your laser software.

### Deskew enabled

Uses four selected camera points to flatten the target area into a square or rectangle.

Enable this after you calibrate the overlay.

### Deskew source points

Format:

```json
[[x,y],[x,y],[x,y],[x,y]]
```

Point order:

1. top-left
2. top-right
3. bottom-right
4. bottom-left

These are raw camera pixel points.

Normally you should use the Camera Overlay Calibration page to generate these rather than typing them manually.

### Deskew output width

Pixel width of the corrected deskew image before final postprocessing.

### Deskew output height

Pixel height of the corrected deskew image before final postprocessing.

### Postprocess enabled

Applies final size, DPI, rotation, and overlay guides to `latest.jpg`.

### Postprocess scale

Scales the processed overlay image.

Use this to fine-tune how much of the corrected source area is included.

Typical tuning is done with small changes.

### Center crop margin

Adds or removes margin around the center-cropped processed image.

### Final size width

Final pixel width of `latest.jpg`.

### Final size height

Final pixel height of `latest.jpg`.

### DPI

Controls the saved overlay image size for use as a reference in laser software.

DPI matters when importing the overlay into software that respects image print size.

### Overlay guides enabled

Enables visible overlay guide features on `latest.jpg`.

### Draw center cross

Draws a center cross on the processed overlay.

### Draw border

Draws a border around the processed overlay.

### Draw corner marks

Draws corner markers to help line up the overlay.

## Usage Notes

Snapshots are used as overlay/reference images. By default, Ray5 Pilot overwrites:

```text
latest.jpg
latest_raw.jpg
```

and does not keep history unless snapshot history is enabled.

---

# Camera Overlay Alignment

## Location

Settings page card:

```text
Camera Overlay Alignment
```

## What It Controls

This card fine-tunes the processed overlay after camera calibration is close but the burn lands slightly off.

Use this card after basic calibration is working.

## Recommended Tuning Order

1. Redo calibration if the overlay is badly off.
2. Adjust Source X/Y offset.
3. Adjust Scale X/Y.
4. Adjust Fine rotation.

Make small changes and retest.

## Settings

### Enable overlay alignment

Turns fine alignment correction on or off.

### Physical width (mm)

Real-world width that `latest.jpg` should represent in your laser software.

Example:

```text
390
```

for a 390 mm wide work area.

### Physical height (mm)

Real-world height that `latest.jpg` should represent in your laser software.

Example:

```text
360
```

for a 360 mm tall work area.

### Source X offset (px)

Moves the selected camera source area before deskew.

Direction:

```text
Positive Source X = samples farther right
Negative Source X = samples farther left
```

Start with small values like:

```text
10
20
```

### Source Y offset (px)

Moves the selected camera source area before deskew.

Direction:

```text
Positive Source Y = samples farther down
Negative Source Y = samples farther up
```

Start with small values like:

```text
10
20
```

### Scale X

Fine horizontal scaling.

Examples:

```text
1.010 = overlay about 1% wider
0.990 = overlay about 1% narrower
```

### Scale Y

Fine vertical scaling.

Examples:

```text
1.010 = overlay about 1% taller
0.990 = overlay about 1% shorter
```

### Fine rotation (degrees)

Small rotation correction after deskew.

Positive rotation turns counter-clockwise in the current pipeline. Verify with a small test.

---

# Imported Jobs

## Location

Settings page card:

```text
Imported Jobs
```

## What It Controls

This card controls local job import and watched-folder behavior.

Imported Jobs are local files stored in Ray5 Pilot before they are framed, uploaded, or uploaded and run.

## Settings

### Imported folder

Local folder where Ray5 Pilot stores imported jobs.

Common value:

```text
imported_jobs
```

### Watched folder

Folder Ray5 Pilot watches for new G-code files.

Common value:

```text
watched_gcode
```

Save/export G-code directly into this folder to auto-import it into Ray5 Pilot.

### Enable watched-folder auto import

When enabled, Ray5 Pilot checks the watched folder and imports new G-code files.

### Watch poll seconds

How often the watched folder is checked.

Example:

```text
3
```

means Ray5 Pilot checks about every 3 seconds.

### Extensions comma list

Allowed G-code file types.

Example:

```text
.gcode,.nc,.gc
```

---

# Framing

## Location

Settings page card:

```text
Framing
```

## What It Controls

This card controls the outline frame generated from imported job bounds.

Framing helps confirm the job fits the material and expected work area before running.

## Settings

### Feedrate

Movement speed used while framing.

### Margin mm

Extra space around job bounds.

Example:

```text
2
```

adds 2 mm around each side of the job frame.

### Force laser off

Sends a laser-off command before framing for safety.

Recommended: enabled.

### Validate bounds before frame

Blocks frames that would move outside the configured machine area.

Recommended: enabled.

### Clamp frame margin to machine area

If the frame margin would go outside the machine area, clamp it instead of failing.

### Machine min X

Minimum safe X coordinate.

### Machine min Y

Minimum safe Y coordinate.

### Machine max X

Maximum safe X coordinate.

This also represents usable bed width.

### Machine max Y

Maximum safe Y coordinate.

This also represents usable bed height.

---

# Manual Controls

## Location

Settings page card:

```text
Manual Controls
```

## What It Controls

This card controls dashboard jog behavior, feedrate defaults, Z jog visibility, and preset movement.

## Settings

### Default jog step (mm)

Default movement distance for jog buttons.

Example:

```text
10
```

### Default feedrate

Default jog speed.

### Enable Z jog

Usually off for Ray5 laser use.

### Enable preset button

Shows a Dashboard button to move to a configured X/Y position.

### Preset button label

Text shown on the Dashboard preset button.

Example:

```text
Go To Preset
```

### Preset X (mm)

Target X coordinate for the preset move.

### Preset Y (mm)

Target Y coordinate for the preset move.

### Preset feedrate

Speed used for preset movement.

Example use:

```text
Preset X = 0
Preset Y = 355
```

can move near a preferred loading/camera position if within safe limits.

---

# SD Files

## Location

Settings page card:

```text
SD Files
```

## What It Controls

This card controls the SD card file browser on the Dashboard.

## Settings

### Auto refresh seconds (0=manual)

Controls automatic SD file refresh.

```text
0
```

means manual refresh only.

### Show storage summary

Shows total/used SD card space if the Ray5 reports it.

### Enable start actions

Allows starting files from the SD file list.

### Enable delete actions

Allows deleting files from the SD file list.

### Enable preview (if firmware supports it)

Enables preview behavior if supported by the Ray5 firmware.

---

# Timelapse

## Location

Settings page card:

```text
Timelapse
```

## What It Controls

This card controls timelapse capture behavior.

## Settings

### Enable timelapse

Turns timelapse capture on or off.

### Snapshot interval (seconds)

How often to take a timelapse snapshot while timelapse is enabled.

Example:

```text
20
```

takes a frame every 20 seconds.

### Playback FPS
### Final frame delay after job ends

Location:

```text
Settings → Timelapse
```

This setting controls how long Ray5 Pilot waits after a normal job completion before capturing one final timelapse frame.

Default:

```text
3 seconds
```

Valid range:

```text
0 to 30 seconds
```

Use this if your G-code parks the laser head away from the material at the end of the job. Set it to `0` to keep immediate timelapse stop/build behavior.

This delayed final frame is skipped during unsafe or uncertain stop states such as communication-loss lockout, offline, alarm, door, sleep, or not configured.

Controls how fast the final timelapse video plays.

Snapshot interval controls how often frames are captured. Playback FPS controls final video speed.

### Timelapse image source

Options:

```text
Overlay-corrected snapshot
Full raw camera frame
```

Overlay-corrected uses the calibrated snapshot view.

Full raw uses the uncorrected camera frame.

## Job Behavior

Manual Dashboard buttons start and stop timelapse directly.

When timelapse is enabled:

```text
Imported Upload + Run
SD Card Start
```

can arm timelapse automatically.

Job-mode timelapse follows Ray5 state:

```text
Run  = starts capture
Hold = pauses capture
Run  = resumes capture
Idle = stops/saves
```

---

# Upload

## Location

Settings page card:

```text
Upload
```

## What It Controls

This card controls how Ray5 Pilot uploads files to the Ray5 SD card.

## Settings

### Preserve original file content

Recommended.

Uploads file bytes exactly without rewriting G-code.

### Sanitize uploaded filenames

Replaces spaces and special characters with underscores.

Leave off if you want uploaded names to match direct SD copies.

### Auto-shorten long Ray5 filenames

Shortens uploaded filenames longer than 24 characters so they display better on the Ray5 screen.

This helps if you plan to select files directly from the Ray5 touchscreen.

### Screen-compatible rewrite (optional)

Optional rewrite mode.

Can change file contents. Leave off unless troubleshooting.

### Convert M4 to M3

Optional laser command conversion.

Leave off unless your firmware needs it.

### Force extension

Blank is recommended.

Use only if your Ray5 requires a specific extension.

### Normalize line endings

Normalizes line endings in uploaded files.

## G-code Safety Scanner

The Upload card also includes G-code safety scanner settings.

### Reject 3D-printer G-code

Blocks common 3D-printer slicer files before import/upload/run.

Recommended: enabled.

### G-code safety scan lines

Number of lines to scan for printer-only commands.

### Allow unknown G-code

Allows files that are not clearly printer G-code.

Keep enabled for simple laser files.

---

# Job Control

## Location

Settings page card:

```text
Job Control
```

## What It Controls

This card controls Pause, Resume, and Stop behavior.

## Settings

### Stop mode

Common options:

```text
Stop/Abort job with Ctrl-X soft reset
Pause/feed hold only
Disabled
```

Default Stop behavior aborts the current run using:

```text
M5
Ctrl-X soft reset
```

Choose `hold_only` only if you want Stop to behave more like Pause.

### Allow soft reset stop

Required for Stop Job to send Ctrl-X and abort the current run.

### Send laser off before stop

Sends:

```text
M5
```

before aborting.

Recommended: enabled.

### Unlock after reset

Optionally sends:

```text
$X
```

after reset.

Leave off unless you want automatic unlock.

### Refresh status after stop

Polls live status after the stop sequence.

---

# Status / Live Status

## Location

Settings page card:

```text
Status / Live Status
```

## What It Controls

This card controls live machine state and position reporting through the Ray5 ESP3D WebSocket.

## Settings

### Prefer live status

Uses Ray5 ESP3D WebSocket status when available.

If live status is unavailable, the Dashboard shows Offline with zeroed position values.

### WebSocket enabled

Connects to the Ray5 live status WebSocket.

### Debug status logging

Logs every poll/raw status message.

Keep off unless troubleshooting.

### WebSocket port

Common Ray5 value:

```text
8849
```

### WebSocket path

Usually:

```text
/
```

### WebSocket subprotocol

Usually:

```text
arduino
```

### Poll seconds

How often Ray5 Pilot asks for a fresh status line.

### Reconnect seconds

How often Ray5 Pilot attempts to reconnect after WebSocket disconnects.

### Stale after seconds

How old live status can be before it is considered stale.

### Show status source

Shows the status source on the Dashboard.

### Show position source

Shows the position source on the Dashboard.

---

# Live Console

## Location

Settings page card:

```text
Live Console
```

## What It Controls

This card controls manual command sender options for the Dashboard Live Console.

## Settings

### Enable raw console command sender

Allows manual GRBL/Ray5 commands from the Live Console.

Use caution.

### Confirm dangerous raw commands

Prompts before sending commands that can:

- move the machine
- fire the laser
- unlock
- reset
- run files

Recommended: enabled.

---

# Safety

## Location

Settings page card:

```text
Safety
```

## What It Controls

This card controls low-power test fire and laser safety controls.

## Settings

### Enable test fire

Allows the Test Fire button.

Keep disabled unless needed.

### Test fire power (S value)

Known working values can vary by machine.

Current value is sent directly as an M4 S-value.

Allowed range:

```text
0 to 500
```

Default safe test value may be:

```text
S50
```

### Test fire duration (ms)

How long Ray5 Pilot waits before sending laser-off.

Ray5 Pilot sends:

```text
M5
```

after this delay.

Allowed range:

```text
up to 5000 ms
```

## Warning

Test fire still emits laser light.

Use eye protection and fire safety.

---

# Support

## Location

Settings page card:

```text
Support
```

This card is beside the Safety card on wide screens.

## What It Controls

This is an informational support card. It does not write to config and does not affect machine behavior.

## Items

### GitHub Repository

Opens the Ray5 Pilot GitHub repository.

```text
https://github.com/P0k3sm0t/Ray5-Pilot
```

### Open an Issue

Opens the GitHub issue page for bug reports, feature requests, logs, or screenshots.

```text
https://github.com/P0k3sm0t/Ray5-Pilot/issues/new
```

### Wiki Home

Opens the Ray5 Pilot Wiki.

```text
https://github.com/P0k3sm0t/Ray5-Pilot/wiki
```

### Longer support

Opens the Longer firmware/support download page.

```text
https://eu.longer.net/pages/download-firmware
```

### Update

The Support card update area shows:

- local version
- update availability
- update/install status message
- **Update Ray5 Pilot** when an official release is installable
- **Download Latest Source** for manual source downloads

The manual **Check for Updates** button was removed. Ray5 Pilot checks automatically at startup, refreshes when Settings opens, and uses stale-safe cached refreshes while Settings remains open.

Normal update checking uses the latest GitHub Release metadata:

```text
https://api.github.com/repos/P0k3sm0t/Ray5-Pilot/releases/latest
```

**Update Ray5 Pilot** only appears when:

- local `VERSION` is older than the latest release tag
- an uploaded release ZIP asset exists
- a valid SHA-256 checksum is available from either a matching `*.sha256.txt` sidecar or GitHub release asset digest metadata

The in-app updater blocks `main.zip` / `refs/heads/main` install paths. Main-branch source downloads are for manual/beta testing only.

### Download Latest Source

Opens/downloads source manually. This does not install automatically, does not modify files, and does not update `config.json`.

Use this when you want to inspect files, try beta source manually, or avoid the built-in updater.
---

# Saving Settings

After changing settings, scroll to the bottom and click:

```text
Save Config
```

This writes changes to local:

```text
config.json
```

Some settings may require restarting Ray5 Pilot.

Recommended save workflow:

1. Change one group of settings.
2. Click **Save Config**.
3. Restart Ray5 Pilot if needed.
4. Test the affected feature.
5. Continue with the next group only after confirming behavior.

---

# Suggested First-Time Setup Order

For a first-time setup, use this order:

1. Ray5 Network
2. Web UI
3. Camera
4. Camera Processing / Deskew
5. Camera Overlay Alignment
6. Imported Jobs
7. Framing
8. Manual Controls
9. SD Files
10. Upload
11. Job Control
12. Status / Live Status
13. Safety
14. Timelapse

Do not change everything at once.

---

# Troubleshooting Tips

## Settings Do Not Save

Check:

- Ray5 Pilot console/log output
- `config.json` file permissions
- invalid values in the form
- whether the app needs restart

## Camera Settings Changed but Dashboard Still Looks Old

Try:

- Save Config
- Restart Ray5 Pilot
- Hard refresh browser with `Ctrl + F5`
- Check the camera URL with another tool

## Ray5 Network Settings Changed but Still Offline

Try:

- Restart Ray5 Pilot
- Power-cycle the Ray5
- Confirm IP address
- Confirm HTTP port `8848`
- Confirm WebSocket port `8849`
- Check System Check on the Dashboard

## Overlay Still Does Not Line Up

Use the recommended tuning order:

```text
Calibration first
Source X/Y offset second
Scale X/Y third
Fine rotation last
```

Make small changes and retest after each change.

---

# Summary

The Settings page is the main configuration area for Ray5 Pilot.

Use it to configure:

```text
Ray5 connection
Web UI access
Camera stream
Overlay processing
Imported jobs
Framing
Manual controls
SD files
Timelapse
Upload behavior
Job control
Live status
Live console
Safety controls
GitHub support/update access
```

Change settings carefully, save, restart if needed, and test with small safe actions before running real jobs.
