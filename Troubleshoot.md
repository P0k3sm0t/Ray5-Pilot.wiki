# Ray5 Pilot Troubleshooting Guide

This guide helps diagnose common Ray5 Pilot issues with Ray5 connectivity, SD card files, camera feeds, overlays, timelapse, firmware settings, uploads, and dashboard behavior.

Ray5 Pilot controls a laser engraver. Always keep the machine supervised, use proper eye protection and fire safety, and test changes carefully.

---

## Quick First Checks

## v1.1.2 Troubleshooting Notes

### Start Timelapse Does Nothing

Manual Start Timelapse only works while the Ray5 is confirmed in `Run` state.

It will not start from:

- Idle
- Hold
- Door
- Alarm
- Sleep
- Offline
- Unknown
- communication-loss safety lockout

If you want automatic timelapse, start the job through Imported Upload + Run or SD Start with timelapse enabled.

### Timelapse Is Already Active

Ray5 Pilot prevents duplicate timelapse sessions.

If a timelapse is already armed, running, paused, stopping, or building, Manual Start Timelapse is blocked with:

```text
Timelapse is already active.
```

Stop the current timelapse or wait for stop/build to finish before starting another one.

### Communication-Loss Safety Lockout Appeared

This warning means Ray5 Pilot lost communication while a job may have been active or recently started.

Do not clear the warning immediately. First:

1. Check the Ray5 screen.
2. Confirm whether the laser is firing.
3. Confirm whether the machine is running, paused, idle, alarmed, or disconnected.
4. Use Stop Job, Laser Off, or the Ray5 screen controls if needed.
5. Clear the safety lockout only after verifying the machine is safe.

### SD Card Files Is Not Auto-Refreshing

SD auto-refresh pauses during `Run`, `Hold`, `Jog`, `Door`, and communication-loss safety lockout.

This is expected. Manual Refresh remains available, but the Ray5 may not respond while the controller is busy.

### Timelapse Final Frame Did Not Capture

The final frame can fail if the camera/RTSP stream times out.

Try:

- disabling Dashboard live video during the job
- checking Wi-Fi/camera stability
- increasing final frame delay slightly
- confirming the camera works before the job
- checking the console for final-frame retry logs

Ray5 Pilot retries the final frame and continues stop/build even if the final frame cannot be captured.

### Pause / Resume Shows Unexpected Response

Pause uses `!` and Resume uses `~`. These are GRBL real-time commands and may not return normal `ok` text.

Ray5 Pilot treats them as success when they are successfully sent, while real network failures still show errors.

### Loaded Timelapse Disappeared After Delete

This is expected if the currently loaded timelapse was deleted. Ray5 Pilot clears stale playback so the browser cannot replay a deleted cached file.

Start here before changing settings.

1. Confirm the Longer Ray5 is powered on.
2. Confirm the Ray5 and computer are on the same local network.
3. Confirm Ray5 Pilot is running.
4. Open Ray5 Pilot in your browser:

```text
http://127.0.0.1:5050
```

5. Open the Dashboard.
6. Check the **Status / System Check** card.

Expected healthy checks:

```text
Ray5 host configured: Yes
Ray5 HTTP reachable: Yes
Ray5 WebSocket reachable: Yes
PAGEID captured: Yes
SD card list working: Yes
Camera URL configured: Yes or No
Camera test passed: Yes, No, or Unknown depending on camera setup
```

If the Ray5 is off, Ray5-specific checks should show offline or unavailable. Camera checks may still work if the camera is separate from the Ray5.

---

## Ray5 Does Not Connect

### Symptoms

- Status shows **Offline**
- System Check shows **Ray5 HTTP reachable: No**
- System Check shows **Ray5 WebSocket reachable: No**
- SD Card Files do not load
- Console commands do not return expected responses

### Checks

1. Make sure the Ray5 is powered on.
2. Confirm the Ray5 is connected to Wi-Fi.
3. Confirm the Ray5 IP address in Settings is correct.
4. Confirm the HTTP port is correct:

```text
8848
```

5. Confirm the WebSocket port is correct:

```text
8849
```

6. Confirm the WebSocket path is:

```text
/
```

7. Confirm the WebSocket subprotocol is:

```text
arduino
```

### PowerShell Test

Replace the IP with your Ray5 IP:

```powershell
curl.exe "http://YOUR_RAY5_IP:8848/command?commandText=%24%24&PAGEID=0"
```

A response may be empty, `ok`, or the settings may appear through the WebSocket/log stream depending on the Ray5/ESP3D behavior.

### Common Fixes

- Restart Ray5 Pilot.
- Power-cycle the Ray5.
- Confirm the Ray5 IP did not change.
- Use your router/device list to find the current Ray5 IP.
- Avoid guest Wi-Fi networks that isolate devices.
- Avoid Wi-Fi extender modes that place devices on a different subnet.

---

## Status Shows Offline Even Though WebSocket Connected

### Symptoms

- Log says WebSocket connected.
- Dashboard briefly shows Online, then Offline.
- Status source flips between `live_websocket` and `fallback_offline`.

### Explanation

Ray5 Pilot uses live status packets from the Ray5 WebSocket. Short gaps can happen. Ray5 Pilot keeps the last good live status briefly, but if status becomes stale past the configured timeout, it falls back to Offline.

### Checks

Look for log lines like:

```text
Ray5 WebSocket connected
Ray5 WebSocket PAGEID: 0
Ray5 live status active: <Idle|MPos:...|FS:...>
Status source changed: live_websocket
Status source changed: fallback_offline
```

### Fixes

- Confirm the Ray5 is powered on and not sleeping.
- Confirm Wi-Fi is stable.
- Make sure the Ray5 and PC are on the same network.
- If you manually changed `status.live_status_stale_seconds`, try the default value:

```text
15
```

---

## PAGEID Captured Shows No

### Symptoms

- Ray5 HTTP reachable: Yes
- Ray5 WebSocket reachable: Yes or No
- PAGEID captured: No
- Some commands may fail or not behave correctly

### Explanation

PAGEID is captured from the Ray5/ESP3D WebSocket session. Some Ray5 command paths require it.

### Fixes

1. Wait a few seconds after startup.
2. Refresh the Dashboard.
3. Restart Ray5 Pilot.
4. Power-cycle the Ray5.
5. Confirm WebSocket port/path/subprotocol settings.

Expected log:

```text
Ray5 WebSocket PAGEID: 0
```

---

## SD Card Files Do Not Show

### Symptoms

- SD Card Files card is empty.
- Refresh SD Files fails.
- System Check says **SD card list working: No** or **Unknown**.

### Checks

1. Make sure the Ray5 is powered on.
2. Make sure the SD card is inserted.
3. Wait 15–30 seconds after powering on the Ray5.
4. Check System Check:
   - Ray5 HTTP reachable should be Yes.
   - SD card list working should become Yes.

### Fixes

- Click **Refresh SD Files**.
- Restart Ray5 Pilot.
- Power-cycle the Ray5.
- Confirm the SD card works from the Ray5 screen.
- Check logs for SD refresh messages.

Expected log examples:

```text
SD refresh requested path=/
SD refresh ok files=...
```

---

## SD Card Files Do Not Auto-Refresh After Ray5 Turns On

### Symptoms

- Ray5 Pilot starts while the laser is off.
- Ray5 is turned on later.
- System Check updates but SD files do not appear.

### Expected Behavior

Ray5 Pilot should auto-refresh SD Card Files when System Check transitions to available.

### Fixes

1. Wait at least 15–30 seconds.
2. Confirm System Check says:
   - Ray5 HTTP reachable: Yes
   - SD card list working: Yes
3. If the table does not update, click **Refresh SD Files**.
4. Restart Ray5 Pilot if auto-refresh does not recover.

---

## Imported Jobs Do Not Auto-Refresh

### Symptoms

- A new file is imported or appears in the watched folder.
- Imported Jobs card does not show it until pressing Refresh.

### Expected Behavior

Imported Jobs should refresh after a manual import and periodically while the dashboard is open.

### Fixes

- Wait up to 5 seconds.
- Press **Refresh** manually.
- Confirm the watched folder path is correct.
- Confirm the file is a supported G-code file.
- Check whether the file was rejected by the safety scanner.

---

## File Was Rejected During Import or Upload

### Symptoms

- File does not appear in Imported Jobs.
- File moves to rejected jobs.
- Message says the file appears to be 3D-printer G-code.

### Explanation

Ray5 Pilot includes a safety scanner to reject obvious 3D-printer slicer files.

It checks for things like:

- Hotend temperature commands
- Bed temperature commands
- Extrusion moves
- 3D-printer slicer metadata
- Printer-only commands

### Fixes

- Verify the file is laser G-code.
- Export the job from your laser software again.
- Check that the file does not contain extrusion or temperature commands.
- Do not bypass the scanner unless you fully understand the file.

---

## Uploaded Filename Does Not Show Clearly on Ray5 Screen

### Explanation

Ray5 Pilot can upload files with long filenames, but the Longer Ray5 touchscreen may not display long filenames clearly.

For files you want to select directly from the Ray5 screen, keep the full filename:

```text
24 characters or less, including the extension
```

### Fixes

- Enable the Upload setting:

```text
Auto-shorten long Ray5 filenames
```

- Or manually rename the file before uploading.

Example screen-friendly filename:

```text
test_grid_390x360.gcode
```

Long filename that may not display clearly:

```text
large_alignment_grid_390x360_final.gcode
```

---

## Upload Works but Upload + Run Does Not

### Checks

1. Confirm Ray5 HTTP reachable is Yes.
2. Confirm PAGEID captured is Yes.
3. Confirm the SD card is inserted.
4. Confirm the file exists in Imported Jobs.
5. Confirm the file is laser-safe G-code.
6. Confirm filename shortening did not create an unexpected duplicate/collision.

### Fixes

- Try Upload only first.
- Refresh SD Card Files.
- Start the file from SD Card Files.
- Check the Live Console and logs for command responses.
- Try a very simple test G-code file.

---

## Stop Job Does Not Stop as Expected

### Explanation

Ray5 Pilot Stop Job defaults to:

```text
M5
Ctrl-X soft reset
```

This is intended to stop laser output and abort the current run.

### Checks

- Confirm the Ray5 is reachable.
- Confirm Live Console shows command responses.
- Confirm the machine is not disconnected/offline.
- Test Stop behavior using a safe small test job.

### Safety

Always keep physical access to the machine. Software stop controls are helpful, but they are not a replacement for supervision, power cutoff access, or fire safety.

---

## Unlock / Clear Alarm Does Not Clear Alarm

### Symptoms

- Alarm remains active after pressing Unlock / Clear Alarm.
- Machine does not resume movement.

### Expected Command Pattern

Ray5 Pilot uses a safe unlock sequence such as:

```text
M5
$X
```

### Fixes

- Confirm the alarm cause is resolved.
- Make sure the laser/head is not physically blocked.
- Power-cycle the Ray5 if alarm cannot be cleared.
- Check the Live Console for command responses.

---

## Test Fire Does Not Fire

### Checks

1. Confirm Test Fire is enabled in Settings.
2. Confirm the configured S value is reasonable.
3. Confirm the Ray5 is connected.
4. Confirm PAGEID captured is Yes.
5. Confirm the laser is not in Alarm, Door, or disconnected state.

### Expected Behavior

Test Fire should send a short laser-on command and then force laser off.

Ray5 Pilot uses a safer default S value such as:

```text
S50
```

### Safety

Only test fire on a fire-safe surface with supervision and proper eye protection.

---

## Camera Feed Does Not Show

### Symptoms

- Video / Camera card shows placeholder.
- Camera test fails.
- System Check says Camera URL configured: Yes but Camera test passed: No or Unknown.

### Checks

1. Confirm the camera is powered on.
2. Confirm the camera is on the same network.
3. Confirm the camera URL is a direct stream URL, not the camera login page.
4. Test the camera stream in another player if possible.

RTSP example:

```text
rtsp://USERNAME:PASSWORD@CAMERA_IP:554/stream1
```

HTTP/MJPEG examples:

```text
http://CAMERA_IP/video
http://USERNAME:PASSWORD@CAMERA_IP:8080/video
```

### Fixes

- Try the lower-resolution camera stream.
- Check username/password.
- Use the direct RTSP or MJPEG URL.
- Press **Test Camera** in Settings.
- Restart Ray5 Pilot after changing camera settings.

---

## Camera Test Passed Shows Unknown While Camera Is Visible

### Explanation

Ray5 Pilot should mark camera health based on backend-confirmed real camera frame reads, not just a browser image load.

### Fixes

- Wait for the live stream to produce a real frame.
- Press **Test Camera**.
- Take a snapshot.
- Check logs for camera read failures.

If the camera is disabled by the user, it should not be marked failed just because the placeholder is shown.

---

## Camera Overlay Does Not Align

### Checks

- Confirm calibration was performed carefully.
- Confirm the correct work area size is configured.
- Use the processed overlay image, not the raw image.
- Verify your laser software reference image is scaled correctly.

Common files:

```text
latest_raw.jpg = raw camera snapshot
latest.jpg     = processed/corrected overlay image
```

### X/Y Offset Adjustment

Use small source offset adjustments.

```text
Positive Source X = samples farther right in the raw image
Negative Source X = samples farther left

Positive Source Y = samples farther down
Negative Source Y = samples farther up
```

Adjust in small steps such as:

```text
10 px
20 px
```

Then retest.

### Scale Adjustment

If the overlay is close but slightly too large or too small, adjust scale gradually.

Example:

```text
0.95
0.98
1.00
1.02
```

Use small changes and retest with a grid.

### Full Overlay Guide

Use the full overlay guide:

[Camera Overlay Configuration and Setup Guide](https://github.com/P0k3sm0t/Ray5-Pilot/wiki/Camera-overlay-configuration-and-setup-guide)

---

## Timelapse Does Not Start

### Checks

1. Confirm Timelapse is enabled in Settings.
2. Confirm camera is configured and working.
3. Confirm interval is valid.
4. Confirm Timelapse output folder exists or can be created.

### Manual Timelapse

Manual Start should start timelapse directly and Manual Stop should stop/save it.

Manual timelapse is independent from Ray5 Run/Hold/Idle state.

### Job Timelapse

Job-mode timelapse can be armed by:

- Imported Upload + Run
- SD Card Start

Then machine state controls capture:

```text
Run  → start/resume
Hold → pause
Idle → stop/save
```

Upload only does not arm timelapse.

---

## Timelapse Frames Are Created but No MP4 Is Built

### Explanation

MP4 creation requires `ffmpeg`.

If `ffmpeg` is not available, Ray5 Pilot should preserve the frames and show a warning instead of silently failing.

### Fixes

- Install ffmpeg.
- Confirm ffmpeg is available on PATH.
- Restart Ray5 Pilot.
- Try another short timelapse.

---

## Timelapse Affects Overlay Snapshot Files

### Expected Current Behavior

Timelapse should not overwrite:

```text
camera_captures/latest.jpg
camera_captures/latest_raw.jpg
```

Timelapse frames should be written directly to the active timelapse session folder.

### If This Happens

- Confirm you are on a recent Ray5 Pilot version.
- Check whether timelapse source is raw or processed.
- Confirm the timelapse output folder is separate from `camera_captures`.

---

## Firmware Settings Do Not Load

### Symptoms

- Firmware Settings page shows zero settings.
- Raw output shows only `ok`.
- Table does not populate.

### Explanation

Some Ray5/ESP3D responses arrive asynchronously. `$$` may return `ok` immediately while the actual settings lines arrive through the WebSocket stream.

### Fixes

1. Make sure Ray5 WebSocket is reachable.
2. Make sure PAGEID captured is Yes.
3. Click **Refresh from Ray5**.
4. Wait several seconds.
5. Check the raw `$$` output block.

Expected settings look like:

```text
$0=10
$1=25
$30=1000
$32=1
$130=400.000
```

---

## Firmware Settings Save Does Not Work

### Checks

- Only changed rows should be saved.
- Values must be numeric.
- The command must be a safe `$number=value` setting.
- Arbitrary commands and reset commands are not allowed.

### Safety

Always click **Download Backup** before changing firmware settings.

Do not change settings unless you understand what they do.

Changing settings can affect:

- Motion limits
- Homing
- Acceleration
- Travel
- Laser behavior

---

## Manual Controls Do Not Move

### Checks

1. Confirm Ray5 status is Online.
2. Confirm Alarm is Clear.
3. Confirm step size is valid.
4. Confirm feedrate is valid.
5. Confirm the machine is not in Hold, Alarm, Door, or disconnected state.

### Diagonal Moves

Diagonal jog buttons should send a combined XY jog command, not two separate moves.

Example concept:

```text
$J=G91 G21 X10 Y10 F500
```

### Center Button

The Center button moves to the configured bed/work-area center.

If the center is wrong, check the configured machine limits or bed size.

---

## Live Console Does Not Auto-Scroll

### Expected Behavior

Live Console should scroll to the newest line unless you manually scrolled up.

### Fixes

- Scroll to the bottom manually.
- Refresh the page.
- Restart Ray5 Pilot if the console stops updating.

---

## Browser Page Looks Wrong or Old

### Symptoms

- Layout looks old.
- Buttons missing.
- Settings text not updated.

### Fixes

- Hard refresh the browser:

```text
Ctrl + F5
```

- Close and reopen the browser tab.
- Restart Ray5 Pilot.
- Confirm the version/cache-busting reference is current, for example:

```text
setup.js?v=1.0.7
```

---

## Port Already in Use

### Symptoms

- Ray5 Pilot will not start.
- Console says the address or port is already in use.

### Fixes

- Close the other Ray5 Pilot console window.
- Stop the previous process with `CTRL + C`.
- Restart Ray5 Pilot.
- Reboot the computer if you cannot find the old process.

---

## Config Problems

### config.json Missing

Ray5 Pilot may create or use local config defaults depending on the current version.

Use:

```text
config.example.json
```

as a template if needed.

### Bad JSON

If config fails to load, validate it:

```cmd
python -m json.tool config.json
```

Fix any missing commas, invalid quotes, or broken braces.

### Do Not Commit config.json

`config.json` is local/private and should not be uploaded to GitHub.

---

## What to Include When Reporting a Problem

When asking for help, include:

- Ray5 Pilot version
- Windows version if relevant
- Ray5 IP/port setup, with private info masked if needed
- What page/card has the issue
- What button/action caused it
- Relevant Live Console output
- Relevant terminal log output
- Screenshot if it is a layout/UI problem
- Whether Ray5 HTTP, WebSocket, PAGEID, and SD checks are Yes/No
- Whether the camera is RTSP, HTTP/MJPEG, or snapshot URL
- Whether the issue happens after restart

Do not post real passwords, tokens, private camera URLs, or full credentials.

---

## Safe Recovery Steps

If something seems wrong:

1. Stop the current job if safe to do so.
2. Turn off laser output if needed.
3. Power-cycle the Ray5.
4. Restart Ray5 Pilot.
5. Refresh the browser.
6. Confirm System Check.
7. Use small test moves or simple test files before running a full job again.
