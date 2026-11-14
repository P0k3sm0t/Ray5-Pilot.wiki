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

In V2.0.1, the launcher installs `imageio-ffmpeg`, which supplies FFmpeg on supported platforms. System FFmpeg on PATH is a fallback. The same executable is used for configured FFmpeg camera capture and MP4 encoding. Mixed-resolution frames fit into a consistent video size without cropping.

Playing a saved video replaces the Dashboard preview without changing the saved camera setting or closing a live pop-out. Choose **Enable Video** to return to the preview. If autoplay is blocked, press Play in the player. Missing and unreadable files show a playback error.

## Recoverable sessions

If Pilot exits or encoding fails, captured JPEGs may remain in a `session_...` folder. Back up that folder, then choose **Recover Video**. The camera and laser do not need to be connected. V2.0.1 can retry an older failed output and handle gaps in frame numbering.

Failed builds leave the frames in place and do not publish a partial MP4. Manual recovery also keeps the JPEGs after success; only choose **Delete Frames** after checking playback. Normal automatic job saving still cleans up its session after a successful build. Updater installation is blocked while timelapse is armed, recording, or saving.

## Troubleshooting

| Problem | Fix |
|---|---|
| Timelapse will not start | Enable timelapse, verify the camera and fresh Run status; manual start is blocked while idle |
| MP4 build fails | Read the error shown in Pilot. Rerun the launcher if FFmpeg is missing, check writable storage, and keep the frames |
| No frames captured | Check camera preview and **Take Snapshot**. A stream timeout is a capture problem, not an MP4 build failure |
| Timelapse blocked by lockout | Clear lockout only after checking the machine |
| Video is too fast | Lower Playback FPS or capture more frames |
| Video is too slow | Raise Playback FPS or increase snapshot interval |
| No final parked-head shot | Increase Final frame delay |
| Saved video missing | Check recoverable sessions |
| Wrong view captured | Change image source in Settings |
| Recording fails after Open Video | Check the capture error and close unused external camera viewers. A successful later frame clears transient errors |
