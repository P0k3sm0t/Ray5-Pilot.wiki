# Ray5 Pilot Timelapse Card Guide

This guide explains how to use the Ray5 Pilot **Timelapse** card on the Dashboard, how manual and job-based timelapse capture work, and how to manage saved timelapse files.

Ray5 Pilot timelapse capture depends on a working camera setup. Configure and test the camera before relying on timelapse.

---

## Safety Notice

Ray5 Pilot controls a laser engraver. Always supervise laser operation.

Timelapse does not make a laser job safer. Keep normal laser safety in place:

- Use eye protection.
- Use an enclosure when possible.
- Keep air assist and ventilation working.
- Keep fire safety equipment nearby.
- Do not leave the laser unattended.
- Confirm the camera and timelapse are working before running long jobs.

---

## What the Timelapse Card Does

The Dashboard **Timelapse** card lets you:

- View saved timelapse videos.
- Select timelapse files.
- Delete selected timelapse files.
- Play a saved timelapse in the main Video / Camera card.
- Manually start timelapse capture.
- Manually stop timelapse capture.
- See timelapse status and messages.

Timelapse can also be automatically armed when starting a job from Ray5 Pilot, depending on your Settings.

---

## Timelapse Card Location

The Timelapse card is on the Dashboard.

In the current Dashboard layout, it appears near the top as a full-width card.

## Timelapse Settings Location

Timelapse behavior is configured in:

```text
Settings → Timelapse
```

Important Settings include:

- Enable timelapse
- Snapshot interval
- Playback FPS
- Timelapse image source
- Final frame delay after job ends

The Dashboard Timelapse card controls starting, stopping, playing, and deleting timelapse files. The Settings page controls how timelapse capture behaves.

---

## Required Camera Setup

Timelapse requires a camera source.

Before using timelapse:

1. Open **Settings**.
2. Configure the camera stream or snapshot URL.
3. Save settings.
4. Test the camera.
5. Confirm the Dashboard camera preview or snapshot capture works.

If the camera cannot capture frames, timelapse cannot create useful output.

Common camera stream examples:

```text
rtsp://USERNAME:PASSWORD@CAMERA_IP:554/stream1
http://CAMERA_IP/video
http://USERNAME:PASSWORD@CAMERA_IP:8080/video
```

Do not use the camera’s normal login page. Use the direct stream or snapshot URL.

---

## Timelapse Settings Explained

### Final frame delay after job ends

The **Final frame delay after job ends (seconds)** setting waits briefly after a normal job completion before capturing one final timelapse frame.

Default:

```text
3 seconds
```

Valid range:

```text
0 to 30 seconds
```

Use this when your G-code parks the laser head away from the material at the end of the job. The delay gives the park move time to complete so the final frame can show the finished work area.

Set this value to `0` to keep immediate stop/build behavior.

The delayed final frame is used only for normal job-mode completion. It is skipped for unsafe or uncertain stop reasons such as offline, alarm, door, sleep, not configured, or communication-loss safety lockout.

### Enable timelapse

Turns timelapse support on or off.

If this is disabled:

- Manual timelapse start should be blocked.
- Job-based timelapse should not arm.
- Timelapse controls may still show files already saved.

### Snapshot interval

Controls how often Ray5 Pilot captures a timelapse frame while timelapse is running.

Example:

```text
20
```

means one frame every 20 seconds.

A shorter interval captures more frames and creates smoother timelapses, but uses more storage.

A longer interval captures fewer frames and uses less storage.

### Playback FPS

Controls how fast the final timelapse video plays.

This is separate from snapshot interval.

Example:

```text
Snapshot interval: 20 seconds
Playback FPS: 10
```

This means Ray5 Pilot captures one frame every 20 seconds, then plays the final video at 10 frames per second.

### Timelapse image source

This controls what kind of image is captured for timelapse frames.

Common options:

```text
Overlay-corrected snapshot
Full raw camera frame
```

#### Overlay-corrected snapshot

Uses the calibrated/processed overlay view.

This can be useful if you want the timelapse to match your overlay-corrected bed view.

#### Full raw camera frame

Uses the uncorrected camera frame.

This can be useful if you want the full camera view exactly as the camera sees it.

---

## Manual Timelapse Workflow

Manual timelapse is controlled directly from the Dashboard Timelapse card.

Use manual timelapse when you want to record without tying capture to a Ray5 job state.

### Start Manual Timelapse

1. Confirm the camera is configured and working.
2. Confirm Timelapse is enabled in Settings.
3. Open the Dashboard.
4. Find the Timelapse card.
5. Click **Start Timelapse**.
6. Ray5 Pilot begins capturing frames at the configured interval.

Manual timelapse does not depend on the Ray5 being in Run/Hold/Idle state.

### Stop Manual Timelapse

1. Click **Stop Timelapse**.
2. Ray5 Pilot stops capturing frames.
3. Ray5 Pilot attempts to build/save the timelapse output.
4. The resulting file should appear in the Timelapse card when available.

Manual timelapse starts and stops when you tell it to.

---

## Job-Based Timelapse Workflow

Job-based timelapse is used when Ray5 Pilot starts a job.

When timelapse is enabled, it can be armed by:

- Imported Jobs → Upload + Run
- SD Card Files → Start

Then Ray5 Pilot watches the Ray5 machine state.

Expected behavior:

```text
Run  → start or resume capture
Hold → pause capture
Run  → resume capture
Idle → stop and save
```

### Imported Jobs: Upload + Run

If you use **Upload + Run** from Imported Jobs and timelapse is enabled, Ray5 Pilot can arm timelapse for that job.

Important:

```text
Imported Upload Only does not arm timelapse.
Imported Upload + Run can arm timelapse.
```

### SD Card Files: Start

If you start a file from the SD Card Files card and timelapse is enabled, Ray5 Pilot can arm timelapse for that job.

### Pause / Hold Behavior

When the Ray5 enters Hold, job-based timelapse should pause capture instead of ending the session.

When the Ray5 returns to Run, capture should resume in the same session.

### Idle / End Behavior

When the job ends and the Ray5 returns to Idle, job-based timelapse should stop and save.

---

## Timelapse File List

The Timelapse card can list saved timelapse files.

Typical actions:

- Refresh file list
- Select files
- Select all
- Clear selection
- Delete selected
- Play a file

The file list helps manage timelapse output without leaving Ray5 Pilot.

---

## Playing a Timelapse

A saved timelapse can be played from the Timelapse card.

Expected behavior:

1. Click **Play** on a timelapse file.
2. Ray5 Pilot uses the main Video / Camera card for playback.
3. Live camera feed is disabled while timelapse playback is active.
4. The selected timelapse plays in the Video / Camera area.
5. Live video remains disabled until you manually re-enable it.

This prevents the live camera stream and video playback from fighting over the same display area.

---

## Deleting Timelapse Files

Use the Timelapse card to select and delete saved timelapse files.

Typical workflow:

1. Select one or more timelapse files.
2. Click **Delete Selected**.
3. Confirm the delete prompt if shown.
4. Ray5 Pilot deletes the selected timelapse files.
5. Matching session folders may also be safely cleaned up when possible.

Deleting timelapse files does not delete normal camera overlay snapshots unless they are separately stored in the same timelapse session output.

---

## Timelapse Output and Session Folders

Ray5 Pilot stores timelapse frames and output separately from normal overlay snapshot files.

Timelapse output is usually stored under the configured timelapse output directory, such as:

```text
timelapse
```

Session folders may use names like:

```text
session_<session_id>
```

Video files may use names like:

```text
timelapse_<jobname>_<session_id>.mp4
timelapse_<session_id>.mp4
```

Ray5 Pilot attempts to keep timelapse capture isolated from normal camera overlay files.

Timelapse should not overwrite:

```text
camera_captures/latest.jpg
camera_captures/latest_raw.jpg
```

Those files are used by normal overlay/snapshot features.

---

## MP4 Creation and ffmpeg

Ray5 Pilot may use `ffmpeg` to build MP4 timelapse videos.

If `ffmpeg` is available:

- Ray5 Pilot can build an MP4 after capture stops.
- Successful video builds may clean up matching session frame folders.

If `ffmpeg` is not available:

- Ray5 Pilot should keep captured frames.
- A warning may be shown.
- No MP4 may be created.

### If No MP4 Is Created

Check:

- Is `ffmpeg` installed?
- Is `ffmpeg` available on PATH?
- Did frames actually capture?
- Did the camera fail during the session?
- Did the session stop correctly?

---

## Timelapse Messages

The Timelapse card includes a message/status area.

Messages may include:

- Timelapse started
- Timelapse stopped
- Timelapse disabled
- No frames captured
- Video saved
- Build failed
- ffmpeg missing
- Delete successful
- Load/refresh failed

If something goes wrong, check the message at the bottom of the Timelapse card and the Ray5 Pilot console logs.

---

## Common Problems

### Start Timelapse Does Nothing

Check:

- Timelapse is enabled in Settings.
- Camera is enabled.
- Camera test passed.
- Camera URL is correct.
- Snapshot interval is valid.
- Ray5 Pilot logs for camera errors.

### Timelapse Starts but Captures No Frames

Check:

- Camera stream is reachable.
- Camera does not require a browser login page.
- RTSP/HTTP stream works outside Ray5 Pilot.
- Capture method is correct.
- Timeout is high enough.
- The camera is not blocked by another program.

### Job-Based Timelapse Does Not Start

Check:

- Timelapse is enabled in Settings.
- You used **Upload + Run**, not Upload Only.
- Or you used **Start** from SD Card Files.
- Ray5 live status is working.
- Ray5 state changes to Run.
- The job actually starts.

### Timelapse Stops Too Early

Check:

- Whether the Ray5 went Idle.
- Whether the Ray5 went Offline.
- Whether the job ended.
- Whether this was a manual or job-based timelapse.
- Whether the camera failed.

Manual timelapse should be stopped by the manual Stop Timelapse button.

Job-based timelapse follows machine state.

### Timelapse Pauses During Hold

This is expected for job-based timelapse.

Ray5 state behavior:

```text
Hold = pause capture
Run  = resume capture
```

### Timelapse Video Plays Instead of Live Camera

This is expected when playing a saved timelapse.

Ray5 Pilot uses the Video / Camera card for playback and disables live camera while the timelapse is playing.

To return to live camera, use the dashboard camera/video controls to re-enable live video.

### Timelapse Affects Overlay Snapshot Files

Current expected behavior is that timelapse output is separated from normal overlay snapshot files.

It should not overwrite:

```text
camera_captures/latest.jpg
camera_captures/latest_raw.jpg
```

If this happens, confirm you are using a current Ray5 Pilot version and check your timelapse output folder settings.

---

## Recommended First Timelapse Test

Before relying on timelapse for a long laser job, run a short test.

1. Configure and test the camera.
2. Enable Timelapse in Settings.
3. Set Snapshot interval to a short value for testing, such as:

```text
5
```

4. Open the Dashboard.
5. Click **Start Timelapse**.
6. Wait for several captures.
7. Click **Stop Timelapse**.
8. Confirm a timelapse file or frame session was created.
9. Play the saved timelapse.
10. Delete the test file if it is no longer needed.

After testing, set the Snapshot interval back to your preferred normal value.

---

## Best Practices

- Test the camera before starting a real timelapse.
- Use manual timelapse first to confirm capture works.
- Use job-based timelapse after manual capture is proven.
- Use a reasonable snapshot interval.
- Keep enough disk space available.
- Install `ffmpeg` if you want MP4 output.
- Keep timelapse output separate from normal camera overlay snapshots.
- Delete old timelapse files when they are no longer needed.
- Do not rely on timelapse as a safety monitor.
- Always supervise the laser directly.

---

## Summary

The Timelapse card lets you manage timelapse capture and playback from the Ray5 Pilot Dashboard.

Basic manual workflow:

```text
Enable Timelapse
Test Camera
Start Timelapse
Stop Timelapse
Play saved timelapse
```

Basic job workflow:

```text
Enable Timelapse
Use Imported Upload + Run or SD Start
Ray5 Run starts capture
Ray5 Hold pauses capture
Ray5 Idle stops and saves
```

Use the Settings page to configure timelapse behavior, and use the Dashboard Timelapse card to start, stop, play, refresh, select, and delete timelapse files.

## Manual Start / Stop Behavior

Manual **Start Timelapse** only starts capture when Ray5 Pilot confirms the Ray5 is currently in `Run` state.

If the Ray5 is not running, manual start is blocked with this message:

```text
Timelapse can only be manually started while the Ray5 is running.
```

Manual Start also checks that no timelapse is already active. If a timelapse is already armed, running, paused, stopping, or building, Ray5 Pilot blocks a second start with:

```text
Timelapse is already active.
```

When manual start is allowed, it uses the same job-mode behavior as automatically started timelapse sessions:

- `Hold` pauses capture.
- `Run` resumes capture.
- `Idle` queues stop/save/build.
- final-frame delay applies after normal completion.
- duplicate stop/build protection remains active.

Manual **Stop Timelapse** shows a confirmation prompt before stopping and saving/building output.

Stop Timelapse can stop an active timelapse that is armed, running, or paused. If a timelapse is already stopping/building, Ray5 Pilot reports that stop is already in progress instead of starting another stop/build worker.

## Background Stop / Save / Build Behavior

Starting in v1.1.2, job-mode timelapse stop/save/build work runs in the background instead of blocking Dashboard status polling.

Current behavior:

```text
Ray5 state changes to Idle or terminal state
→ Ray5 Pilot queues timelapse stop/save/build in the background
→ /api/status returns quickly
→ Timelapse card updates after output is complete
```

Ray5 Pilot prevents duplicate stop/build workers for the same timelapse session. Duplicate stop/build requests are ignored and throttled in the log so the console remains readable.

## Completed and Deleted Playback Behavior

When a saved timelapse finishes playing in the Video / Camera card, Ray5 Pilot keeps the completed timelapse visible until live video is re-enabled, another timelapse is selected, or the loaded timelapse is deleted.

If the currently loaded timelapse is deleted, Ray5 Pilot clears the stale playback from the Video / Camera card. This prevents the browser from replaying a deleted video from cached media.

Expected behavior:

```text
Loaded timelapse is deleted
→ Video / Camera card clears the video
→ placeholder or deleted-file message appears
→ deleted timelapse can no longer be replayed from the card
```
