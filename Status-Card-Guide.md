# Ray5 Pilot Status Card Guide

This guide explains the Ray5 Pilot **Status** card on the Dashboard, what each field means, how the System Check works, and how to use the information for troubleshooting.

The Status card is the main place to quickly confirm whether Ray5 Pilot can communicate with the Ray5, whether live status is working, whether the camera is configured, and whether a source update is available.

---

## Safety Notice

## v1.1.2 Status Behavior Notes

The Status card now helps surface safety and update state more clearly.

Important v1.1.2 behavior:

- shows communication-loss safety lockout when Ray5 Pilot loses communication during a possible active job
- provides **Clear Safety Lockout** only as a user acknowledgement after checking the machine
- reports Ray5 Pilot version/update state separately from machine communication state
- continues status/WebSocket reconnect attempts during lockout
- keeps `/api/status` responsive while timelapse stop/save/build work runs in the background

The **Update** field refers to Ray5 Pilot software update status. The communication-loss warning refers to Ray5/machine communication safety and active-job uncertainty.

Ray5 Pilot controls a laser engraver.

The Status card is informational only, but the information shown there can affect how you decide to use machine controls.

Before running a job:

- Confirm the Ray5 is connected and responding.
- Confirm the machine state is safe.
- Confirm the laser is not unexpectedly on.
- Confirm there are no active alarms.
- Use proper eye protection, enclosure, ventilation, air assist, and fire safety.
- Never leave the laser unattended.

If status information looks wrong or stale, stop and troubleshoot before running a job.

---

## Where the Status Card Is Located

The Status card is on the Ray5 Pilot Dashboard.

In the current Dashboard layout, it appears in the middle dashboard row beside:

```text
Video / Camera
Manual Controls
```

The Status card is intended to give a fast overview of:

- Communication-loss safety warning and Clear Safety Lockout action when Ray5 communication is lost during a possible active job
- Ray5 machine state
- Current position
- Feed and laser output values
- Alarm/job state
- Connection state
- Live status source
- System Check results
- Ray5 Pilot version
- Update status

---

## Communication-Loss Safety Warning

Ray5 Pilot includes a communication-loss safety lockout for situations where communication with the Ray5 is lost while a job may still be active.

This warning can appear in the Status card if Ray5 Pilot detects that:

- a job was recently started from Imported Jobs
- a job was recently started from SD Card Files
- the last known machine state was `Run`
- the last known machine state was `Hold`
- the last known machine state was `Jog`
- the Ray5 becomes unreachable while the machine may still be active
- the WebSocket/live status becomes stale during a possible active job

The warning is intentionally conservative. It is designed to stop Ray5 Pilot from resuming normal automatic behavior after reconnecting until the user verifies the real machine state.

### What the Warning Means

If this warning appears, Ray5 Pilot is saying:

```text
Communication was lost while a job may have been active. Verify the Ray5 screen and machine state before continuing.

## Main Status Fields

The upper part of the Status card shows live machine information when available.

Depending on your Ray5 connection state, some values may show:

```text
—
unknown
Offline
not_configured
```

That usually means Ray5 Pilot does not currently have a valid live value for that field.

---

## State

Example values:

```text
Idle
Run
Hold
Alarm
Door
Sleep
Offline
Unknown
```

### What It Means

The **State** field shows the Ray5 controller state when live status is available.

Common states:

| State | Meaning |
|---|---|
| Idle | Machine is connected and not running a job |
| Run | Machine is actively running |
| Hold | Machine is paused/held |
| Alarm | Controller is in alarm state |
| Door | Door/safety state reported by firmware |
| Sleep | Controller sleep state |
| Offline | Ray5 Pilot does not currently have live status |
| Unknown | State could not be determined |

### When to Worry

Do not start new motion or jobs if the state is:

```text
Run
Hold
Alarm
Door
Unknown
Offline
```

unless you know exactly why it is showing that state.

---

## PageID

### What It Means

Ray5 Pilot uses the Ray5/ESP3D WebSocket session to capture a `PAGEID`.

Some Ray5/ESP3D command paths may require the current PAGEID.

Example:

```text
PAGEID: 0
```

### Good Value

A valid PAGEID means Ray5 Pilot has captured the WebSocket session identifier.

### Problem Value

If PAGEID is missing or unavailable, some commands may not behave correctly.

Possible causes:

- Ray5 is off.
- WebSocket is disconnected.
- Wrong WebSocket port.
- Wrong WebSocket path/subprotocol.
- Ray5 Pilot started before the Ray5 was ready.

---

## X / Y Position

### What It Means

The Status card shows current X/Y position when available.

Ray5 Pilot may show work position, machine position, or both depending on what the Ray5 reports.

Example:

```text
X: W 10.000 / M 10.000
Y: W 20.000 / M 20.000
```

Possible labels:

```text
W = Work position
M = Machine position
```

### Why It Matters

Position is important for:

- Manual jogging
- Center movement
- Framing
- Preset moves
- Understanding where the laser head is

If X/Y are missing, Ray5 Pilot may not have reliable live coordinate data.

---

## WCO

### What It Means

`WCO` means Work Coordinate Offset.

It is used by GRBL-style status reports to describe the offset between machine coordinates and work coordinates.

Example:

```text
WCO: 0.000,0.000,0.000
```

### When It Matters

WCO matters when troubleshooting coordinate differences between:

```text
Machine position
Work position
Laser software origin
Job origin
```

---

## Feed

### What It Means

The Feed field shows current feedrate information if reported by the Ray5.

Example:

```text
Feed: 0
```

During motion, it may show a non-zero value.

---

## Laser

### What It Means

The Laser field shows current laser/spindle output value if reported.

Example:

```text
Laser: 0
```

If the Ray5 reports active laser output, this value may increase.

### Safety Note

If the Laser value is non-zero when you do not expect it, stop and investigate immediately.

---

## Alarm

### What It Means

The Alarm field shows whether Ray5 Pilot sees an active alarm state.

Possible values:

```text
Clear
Alarm
—
```

### If Alarm Is Active

Do not continue normal operation until the cause is understood.

Common steps:

1. Confirm the machine is physically safe.
2. Confirm the head is not blocked.
3. Confirm limits/endstops are not triggered unexpectedly.
4. Use **Unlock / Clear Alarm** only after the cause is resolved.
5. Power-cycle if the alarm cannot be cleared safely.

---

## Job

### What It Means

The Job field shows job-related state if Ray5 Pilot can determine it.

Possible examples:

```text
Idle
Running
Paused
Unknown
```

This may be based on live status, Ray5 state, or Ray5 Pilot job control context.

---

## Connection

### What It Means

The Connection field summarizes whether Ray5 Pilot currently considers the Ray5 online.

Common values:

```text
Online
Offline
```

### Online

Ray5 Pilot has valid live communication/status.

### Offline

Ray5 Pilot does not currently have valid live communication/status.

If the Ray5 is off, Offline is expected.

---

## Source

### What It Means

Source tells you where the displayed status information came from.

Examples:

```text
live_websocket
fallback_offline
synthetic
```

### live_websocket

Best state. Ray5 Pilot is using real live WebSocket status from the Ray5.

### fallback_offline

Ray5 Pilot could not get current live status, so it is showing offline/fallback values.

### synthetic

Synthetic status is a fallback style used only when real live status is unavailable or configured that way.

For normal use, live WebSocket status is preferred.

---

## Coordinate Source

### What It Means

Coordinate source explains what kind of coordinate data Ray5 Pilot currently has.

Examples:

```text
WPos + MPos
WPos
MPos
—
```

### WPos + MPos

Best case. Ray5 Pilot has both work position and machine position.

### WPos

Only work position is available.

### MPos

Only machine position is available.

### —

No reliable coordinate source is currently available.

---

## Last Update

### What It Means

Last Update shows when Ray5 Pilot last updated the status data.

If the timestamp is old or not changing, live status may be stale.

### Troubleshooting

If Last Update stops updating:

- Confirm Ray5 is powered on.
- Confirm Ray5 is on the network.
- Confirm WebSocket settings.
- Refresh the browser.
- Restart Ray5 Pilot.
- Power-cycle the Ray5.

---

## Version

### What It Means

The Version field shows the current Ray5 Pilot app version read from the root `VERSION` file.

Example:

```text
Version: 1.0.9.2
```

### Why It Matters

This helps confirm which Ray5 Pilot version is running, especially after updating.

If the version does not match what you expected, confirm:

- The correct folder is running.
- The update completed.
- The `VERSION` file has the expected value.
- You refreshed the browser after update.

---

## Update

### What It Means

The Update field shows the cached startup update status.

Examples:

```text
Update: Checking...
Update: Up to date
Update: Update available: 1.0.9.3
Update: Unable to check
```

### Important

This is informational only.

The Dashboard Status card does not install updates.

Actual update controls remain in:

```text
Settings → Support
```

### How the Startup Check Works

When Ray5 Pilot starts, it checks the latest GitHub Release metadata once in the background:

```text
https://api.github.com/repos/P0k3sm0t/Ray5-Pilot/releases/latest
```

It compares the local `VERSION` file against the latest release tag.

The result is cached in memory and returned through `/api/status`.

Ray5 Pilot does not check GitHub every time the Status card refreshes.

### If Update Shows Unable to Check

Possible causes:

- No internet connection.
- GitHub is unreachable.
- GitHub API rate limit or network issue.
- Local firewall blocked the request.
- Startup check timed out.
- GitHub release metadata could not be read.

Open:

```text
Settings → Support
```

to trigger a Settings-page refresh of the cached update status.

---

# System Check

The lower part of the Status card includes the **System Check** section.

System Check gives quick Yes/No/Unknown indicators for major Ray5 Pilot subsystems.

---

## Ray5 Host Configured

### Meaning

Checks whether a Ray5 host/IP is configured in Settings.

Good value:

```text
Yes
```

Bad value:

```text
No
```

### If No

Open:

```text
Settings → Ray5 Network
```

Set the Ray5 host/IP address.

---

## Ray5 HTTP Reachable

### Meaning

Checks whether Ray5 Pilot can reach the Ray5 HTTP interface.

The Ray5 usually uses:

```text
HTTP port: 8848
```

### If No

Check:

- Ray5 is powered on.
- Ray5 is connected to Wi-Fi.
- IP address is correct.
- HTTP port is correct.
- PC and Ray5 are on the same network.
- Router/extender is not isolating devices.

PowerShell test example:

```powershell
curl.exe "http://YOUR_RAY5_IP:8848/command?commandText=%24%24&PAGEID=0"
```

---

## Ray5 WebSocket Reachable

### Meaning

Checks whether Ray5 Pilot can connect to the Ray5 live status WebSocket.

The Ray5 commonly uses:

```text
WebSocket port: 8849
Path: /
Subprotocol: arduino
```

### If No

Check:

- Ray5 is powered on.
- WebSocket enabled in Settings.
- WebSocket port is `8849`.
- WebSocket path is `/`.
- WebSocket subprotocol is `arduino`.
- Ray5 and PC are on the same network.

---

## PAGEID Captured

### Meaning

Checks whether Ray5 Pilot captured the Ray5/ESP3D PAGEID from the WebSocket session.

### Good Value

```text
Yes
```

### If No

Possible causes:

- WebSocket is not connected.
- Ray5 is off.
- Ray5 Pilot started before the Ray5 was ready.
- WebSocket settings are wrong.

Try:

1. Wait a few seconds.
2. Refresh the Dashboard.
3. Restart Ray5 Pilot.
4. Power-cycle the Ray5.

---

## SD Card List Working

### Meaning

Checks whether Ray5 Pilot can list files from the Ray5 SD card.

### If No

Check:

- Ray5 is powered on.
- Ray5 HTTP reachable is Yes.
- SD card is inserted.
- SD card is readable from the Ray5.
- Click **Refresh SD Files**.

If Ray5 Pilot starts before the Ray5 is powered on, SD Card Files should update after the Ray5 becomes reachable.

---

## Camera URL Configured

### Meaning

Checks whether a camera URL is configured in Settings.

### Good Value

```text
Yes
```

if you use a camera.

```text
No
```

is fine if you do not use a camera.

### Settings Location

```text
Settings → Camera → Stream URL
```

---

## Camera Test Passed

### Meaning

Shows whether Ray5 Pilot has confirmed a real camera frame/test/capture recently.

Ray5 Pilot should mark camera working only after backend-confirmed real camera operations, such as:

- successful camera test
- successful snapshot capture
- successful real live stream frame read
- successful timelapse frame capture

It should not mark camera working just because the browser loaded a placeholder image.

### If Unknown

Possible causes:

- Camera has not been tested yet.
- Live stream has not produced a confirmed frame.
- Camera URL was recently configured but not tested.
- Camera is disabled.

Try:

1. Open Settings.
2. Confirm Camera is enabled.
3. Confirm Stream URL is correct.
4. Click **Test Camera**.
5. Take a snapshot or start live view.

### If No

Check:

- Camera powered on.
- Direct stream URL is correct.
- Username/password correct.
- Camera is on the same network.
- RTSP/HTTP stream works outside Ray5 Pilot.
- Capture method is correct.

---

# What the Status Card Should Look Like When Healthy

A healthy setup may look like:

```text
State: Idle
PageID: 0
X: W 0.000 / M 0.000
Y: W 355.000 / M 355.000
Feed: 0
Laser: 0
Alarm: Clear
Job: Idle
Connection: Online

Source: live_websocket
Coordinate source: WPos + MPos
Last update: current timestamp
Version: 1.0.9.2
Update: Up to date

System Check:
Ray5 host configured: Yes
Ray5 HTTP reachable: Yes
Ray5 WebSocket reachable: Yes
PAGEID captured: Yes
SD card list working: Yes
Camera URL configured: Yes
Camera test passed: Yes
```

The exact values depend on your machine state and camera setup.

---

# What the Status Card May Show When Ray5 Is Off

If Ray5 Pilot is running but the Ray5 is off:

```text
State: Offline
Connection: Offline
Source: fallback_offline
Coordinate source: —
Ray5 HTTP reachable: No
Ray5 WebSocket reachable: No
PAGEID captured: No
SD card list working: No
```

Camera status may still be Yes if the camera is separate from the Ray5 and still powered on.

---

# Common Problems and Fixes

## Status Stays Offline

Check:

- Ray5 powered on.
- Correct Ray5 IP.
- Correct HTTP/WebSocket ports.
- Same network.
- No guest Wi-Fi isolation.
- No extender subnet issue.

## HTTP Reachable Is Yes but WebSocket Is No

Check:

- WebSocket port is `8849`.
- WebSocket path is `/`.
- WebSocket subprotocol is `arduino`.
- WebSocket enabled in Settings.
- Ray5 firmware/ESP3D status service is running.

## PAGEID Is No

Check WebSocket status first. PAGEID usually requires a working WebSocket session.

## SD Card List Is No

Check HTTP reachability and SD card insertion.

Try **Refresh SD Files**.

## Camera URL Configured Is Yes but Camera Test Passed Is Unknown

Run **Test Camera** from Settings or trigger a real camera snapshot/live stream frame.

## Update Shows Update Available

Open:

```text
Settings → Support
```

If **Update Ray5 Pilot** is visible, use it to update.

Do not update while a laser job is running or paused.

---

# Using the Status Card During Normal Work

Before running a job, check:

```text
Connection: Online
State: Idle
Alarm: Clear
Laser: 0
Ray5 HTTP reachable: Yes
Ray5 WebSocket reachable: Yes
PAGEID captured: Yes
SD card list working: Yes
```

If using camera overlay or timelapse, also check:

```text
Camera URL configured: Yes
Camera test passed: Yes
```

Before changing firmware settings, check:

```text
Connection: Online
State: Idle
```

Before updating Ray5 Pilot, check:

```text
State is not Run
State is not Hold
```

---

# Summary

The Status card is the quick health check for Ray5 Pilot.

It tells you:

- whether Ray5 Pilot can reach the Ray5
- whether live WebSocket status is working
- whether PAGEID was captured
- whether SD card listing is working
- whether camera setup is valid
- what state the Ray5 is in
- what version of Ray5 Pilot is running
- whether a source update is available

Use it before jogging, framing, uploading, running jobs, changing settings, or troubleshooting.
