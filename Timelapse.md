# Timelapse

Ray5 Pilot can capture snapshots during a job and build an MP4 timelapse.

Open the Dashboard's **Timelapse** view. Saved-video Play brings the existing player into Workspace. Recording controls do not start a laser job.

## Dashboard controls

| Control | Use |
|---|---|
| Start Timelapse | Start capture only while fresh online status reports Run |
| Stop Timelapse | Stop capture and build/save video |
| Refresh | Reload saved timelapse list |
| Select All | Select saved videos |
| Delete Selected | Delete selected videos |
| Recoverable Sessions | Rebuild video from preserved frames if a build failed |

## Automatic job behavior

When timelapse is enabled in Settings, Upload + Run and SD Start can arm timelapse automatically.

Normal state behavior:

- Run starts capture.
- Hold pauses capture.
- Run resumes capture.
- Idle stops and saves.

A manual start is rejected while Idle/offline; it is not a way to record a stationary bed. Enable timelapse and confirm the camera works before the job. Recording can use a fallback capture method even when the dashboard preview is disabled.

## Important Settings

| Setting | Meaning |
|---|---|
| Enable timelapse | Turns timelapse support on/off |
| Snapshot interval | Seconds between captured frames |
| Final frame delay | Wait after job ends before final frame |
| Playback FPS | Speed of the final MP4 |
| Image source | Processed overlay or raw camera frame |

## Processed vs raw source

- **Processed overlay** is best when you want the timelapse to match the calibrated bed view.
- **Raw camera frame** is best when you want the full camera view.

## Camera capture behavior

When the live preview is active, timelapse capture can use the latest live preview frame first. This reduces extra camera/RTSP connections during a job. If no fresh live frame is available, Ray5 Pilot falls back to the configured camera capture method.

V2.0.0 shares one reader across Dashboard/pop-out viewers of the same source, keeping the latest-frame cache warm during handoff. Popping out video does not intentionally stop recording. Successful capture clears a previous transient recording error. RTSP opens/reads are bounded; failed sources still need reconnection or working configured fallback. External camera apps use separate connections.

Processed timelapse frames use the same overlay processing path used by normal processed snapshots. Raw timelapse frames preserve the camera frame without overlay correction.

Frames are stored in the timelapse session, not over `camera_captures/latest.jpg` or `latest_raw.jpg`. Stop/save/video building runs in the background; wait for completion before closing Pilot. A final parked-head capture delay applies to normal completion, not a guarantee that an interrupted job finished.

MP4 creation requires ffmpeg on PATH. OpenCV/Pillow installed by the launcher are not a replacement for that executable. Simultaneous list refreshes use the newest response to avoid duplicated saved-video rows.

## Recoverable sessions

If Ray5 Pilot exits or the video build fails, captured frames may remain as a recoverable session. Use Recover to build the MP4 from those frames.

Do not delete session frames before a successful recovery/playback check. Updater installation is blocked while timelapse is armed, recording, or saving/building.

## Troubleshooting

| Problem | Fix |
|---|---|
| Timelapse will not start | Enable timelapse, verify the camera and fresh Run status; manual start is blocked while idle |
| MP4 build fails | Check ffmpeg on PATH, writable storage, and recoverable frames; do not discard the frames |
| Timelapse blocked by lockout | Clear lockout only after checking the machine |
| Video is too fast | Lower Playback FPS or capture more frames |
| Video is too slow | Raise Playback FPS or increase snapshot interval |
| No final parked-head shot | Increase Final frame delay |
| Saved video missing | Check recoverable sessions |
| Wrong view captured | Change image source in Settings |
| Recording fails after Open Video | Use V2.0.0 shared streaming, check the actual capture error and ffmpeg availability, and close unused external camera viewers. A successful later frame clears transient errors |
