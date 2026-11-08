# Dashboard

The Dashboard is the main Ray5 Pilot page. It is where you monitor the Ray5, control jobs, use the camera, manage files, run timelapse, and use manual controls.

Open it at:

```text
http://127.0.0.1:5050
```

## Dashboard navigation and layout

- **Workspace**: Camera & Overlay on the left, Manual Controls beside it, Connection Status below the controls, and job actions below the camera. Live Console stays below the workspace. Narrow screens stack these areas.
- **Jobs & SD Files**: a wider view of the same Imported Jobs and SD Card Files tabs, with selection, upload, and deletion tools.
- **Camera & Alignment**: a larger view of the same camera card, snapshot controls, and expandable Video & alignment tools.
- **Timelapse**: recording, saved-video playback, deletion, recoverable sessions, and frame cleanup.
- **Console & Diagnostics**: command history/sender and expanded machine/system details, including reported coordinates when available.

Switching views preserves existing controls, inputs, file selections, and the camera element. It does not start a job or write settings.

## Job and safety controls

Imported Jobs are local copies: **Frame**, **Upload**, **Upload + Run**, and **Delete** act on that row's file. Upload alone never means start. SD Card Files are already on the Ray5; **Start** uses the machine filename/path, not an imported-job selection. Availability of other SD tools depends on configuration and firmware.

**Stop Job** stays in the top action bar across views. Alarm/unlock and communication-loss recovery warnings remain accessible. Stop can cancel unsent frame commands, but cannot retract motion already accepted upstream or replace a physical emergency stop.

Manual Controls retain the eight-direction X/Y pad, diagonal arrows, Home, Center, preset movement, pump control, pause/resume, unlock, and expandable laser-test controls. Test Fire emits light; keep it disabled unless actively needed with appropriate safety precautions.

Below the camera, use **Take Snapshot**, **Open Folder**, **Open Latest**, or **Open Raw**. Reload, Test Camera, Calibrate Overlay, Open Video, and video enable/disable are under **Video & alignment tools**.

## Normal use flow

1. Check **Status** first.
2. Confirm the machine is idle or in the expected state.
3. Use **Imported Jobs** or **SD Card Files** to select a job.
4. Frame the job.
5. Start only when the bed is clear, material is positioned, and safety is ready.
6. Watch Status, camera, and the machine while it runs.

## What to read first

Before using Dashboard controls, read:

- [Status Card](Status-Card)
- [Manual Controls](Manual-Controls)
- [Jobs and Uploads](Jobs-and-Uploads)
- [SD Card Files](SD-Card-Files)
- [Video and Camera](Video-and-Camera)
- [Timelapse](Timelapse)

## Troubleshooting Dashboard problems

| Problem | Check |
|---|---|
| Dashboard loads but Ray5 is offline | Ray5 IP in Settings, Ray5 power, same network |
| Buttons do nothing | Read the displayed backend error; check connection, Alarm, and safety lockout before assuming a UI fault |
| Status is stale | WebSocket settings and port 8849 |
| SD list does not refresh | Ray5 may be busy, in lockout, or SD API not responding |
| Camera is blank | Camera URL, video enabled, camera reachable |
| Stop did not behave as expected | Job Control settings and Ray5 state |
