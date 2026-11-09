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

Imported Jobs are local copies: **Frame**, **Upload**, **Upload + Run**, and **Delete** act on that row's file. Upload alone never means start. SD Card Files are already on the Ray5; **Start** uses the machine filename/path, not an imported-job selection.

**V2.0.0:** eligible SD rows also offer **Frame**. It requires fresh online Idle status, confirmation, and a successful read of that actual SD file (`/SD/` download or read-only `[ESP221]` fallback). Pilot sends only a generated laser-off rectangle, never runs the original engraving, and never substitutes a same-named local file. Read/validation failures send no motion. Refresh the SD list to retry a previously unavailable read. See [SD Card Files](SD-Card-Files) for requirements and troubleshooting; this addition requires V2.0.0 or later.

**Stop Job** stays in the top action bar across views. Alarm/unlock and communication-loss recovery warnings remain accessible. Stop can cancel unsent frame commands, but cannot retract motion already accepted upstream or replace a physical emergency stop.

Manual Controls retain the eight-direction X/Y pad, diagonal arrows, Home, Center, preset movement, pump control, pause/resume, unlock, and expandable laser-test controls. Test Fire emits light; keep it disabled unless actively needed with appropriate safety precautions.

Below the camera, use **Take Snapshot**, **Open Folder**, **Open Latest**, or **Open Raw**. Reload, Test Camera, Calibrate Overlay, Open Video, and video enable/disable are under **Video & alignment tools**.

The V2.0.0 camera-tool refresh gives the pop-out and calibration pages the same site theme and responsive cards. **Open Video** shows stream status and Refresh/Close controls. **Calibrate Overlay** opens an embedded raw-image workspace with an optional separate window, four corner coordinates, and processing guidance. **Save Calibration** persists points; **Reset** clears only the draft. Take a new snapshot after saving. See [Video and Camera](Video-and-Camera) and [Camera Overlay Calibration](Camera-Overlay-Calibration).

## Normal use flow

1. Check **Status** first.
2. Confirm the machine is idle or in the expected state.
3. Use **Imported Jobs** or **SD Card Files** to select a job.
4. Frame the job using its imported row, or use the SD row's Frame action after successful retrieval. Wait for movement to finish and Idle to return.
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
| SD Frame cannot read the file | A successful listing is not a file download; see the SD read error and refresh after fixing it. No local-copy fallback is used |
| Camera is blank | Camera URL, video enabled, camera reachable |
| Stop did not behave as expected | Job Control settings and Ray5 state |
