# Ray5 Pilot Video / Camera Guide

This guide explains the Ray5 Pilot **Video / Camera** card, live video behavior, snapshots, **Open Video**, camera setup, and common troubleshooting steps.

Ray5 Pilot can use a configured camera stream to show the laser bed, capture snapshots, support overlay/calibration workflows, and provide timelapse frames if timelapse is configured to use the camera.

---

## Safety Notice

A camera view is a helpful reference, but it is not a replacement for direct supervision.

Before running the laser:

- Verify the actual machine position.
- Verify the workpiece is correctly placed.
- Verify the camera is showing the current live scene, not an old/stale frame.
- Use proper laser eye protection, enclosure, ventilation, air assist, and fire safety.
- Never leave the laser unattended.

If the camera image looks frozen, delayed, wrong, or stale, stop and troubleshoot before relying on it.

---

## v1.1.6 Notes

Ray5 Pilot v1.1.6 changed the user-facing video button name:

```text
Old label: Pop Out Video
New label: Open Video
```

The behavior did not change. **Open Video** still opens the live camera/video view in a separate window.

v1.1.6 also improved Dashboard status behavior during large Upload, Upload+Run, and SD Upload operations. This matters because the Status card may now show:

```text
Source: upload_busy
Connection: Busy / Uploading
```

while the Ray5 is busy writing a file to SD. This is expected and is separate from the camera/video state.

---

# Video / Camera Card Overview

The Dashboard Video / Camera card is used for:

- Viewing the configured camera stream.
- Opening the camera stream in a separate window.
- Taking snapshots.
- Opening the latest processed snapshot.
- Opening the latest raw snapshot.
- Starting camera calibration.
- Confirming camera/video setup state.

Depending on your configuration, the card may show:

```text
No stream configured
Video disabled
Camera unavailable
Live video
Snapshot preview
Timelapse playback
```

---

## Camera Setup Requirements

A camera is optional.

If you do not use a camera, it is normal for the card to show a placeholder or no-stream message.

To use camera features, configure the camera in:

```text
Settings → Camera
```

Important settings include:

| Setting | Purpose |
|---|---|
| Camera enabled | Enables camera-related features |
| Stream URL | Main video/live stream URL |
| Snapshot URL | Optional still-image URL |
| Capture method | How Ray5 Pilot captures frames |
| Proxy enabled | Whether Ray5 Pilot proxies the camera stream |
| Mask credentials | Hides camera credentials in displayed text |
| Save history | Saves snapshot history instead of only latest images |
| Output directory | Where camera captures are stored |

---

## Supported Camera URL Types

Common camera stream types include:

```text
rtsp://USERNAME:PASSWORD@CAMERA_IP:554/stream
http://CAMERA_IP/video
http://CAMERA_IP/mjpeg
```

The exact URL depends on your camera model.

Use placeholders in public documentation. Do not commit real usernames, passwords, IPs, or camera URLs.

---

## Enable Video

The **Enable Video** control turns live video display on or off.

When video is enabled:

- Ray5 Pilot attempts to show the configured stream.
- The camera card should show live video if the stream is reachable.
- The camera health/system-check state may update after a real backend-confirmed camera operation.

When video is disabled:

- Ray5 Pilot should stop showing the live feed.
- The card may show a placeholder or disabled message.
- Disabling video should not restart unrelated watcher/WebSocket/runtime services.

---

## Open Video

The **Open Video** button opens the live camera/video view in a separate browser window.

This was previously labeled:

```text
Pop Out Video
```

The new label is:

```text
Open Video
```

### What It Does

Open Video is useful when you want:

- A larger live view.
- A separate camera window while using other Dashboard controls.
- A second monitor or side-by-side view.

### Popup Blocked Message

If the browser blocks the separate window, Ray5 Pilot may show:

```text
Popup blocked. Allow popups to use Open Video.
```

Allow popups for the Ray5 Pilot local page if you want to use this feature.

### Behavior Notes

Open Video should not change the machine state.

It should not start a job, jog the laser, unlock the controller, or change camera settings. It only opens the video view.

---

## Take Snapshot

The **Take Snapshot** button captures a still image from the configured camera.

Depending on configuration, Ray5 Pilot may create:

```text
latest.jpg
latest_raw.jpg
```

Typical behavior:

| File | Meaning |
|---|---|
| latest_raw.jpg | Raw camera frame before processing |
| latest.jpg | Processed/corrected image after configured camera processing |

If snapshot history saving is enabled, Ray5 Pilot may also save timestamped snapshot files.

---

## Open Latest

**Open Latest** opens the most recent processed snapshot.

This is usually:

```text
camera_captures/latest.jpg
```

If no processed snapshot exists, Ray5 Pilot should show a clean message instead of failing silently.

Example:

```text
No latest snapshot is available yet.
```

---

## Open Raw

**Open Raw** opens the most recent raw snapshot.

This is usually:

```text
camera_captures/latest_raw.jpg
```

If no raw snapshot exists, Ray5 Pilot should show a clean message instead of failing silently.

Example:

```text
No raw snapshot is available yet.
```

---

## Camera Calibration

The camera calibration workflow is used to align camera image coordinates with the real laser bed.

Typical route:

```text
/camera/calibration
```

Expected template:

```text
web/templates/camera_calibration.html
```

Calibration is useful for:

- Overlay alignment.
- Bed preview accuracy.
- Corrected/deskewed camera snapshots.
- Better visual placement reference.

### Calibration Notes

- Use a clear, flat reference pattern.
- Make sure the camera is fixed and does not move after calibration.
- Recalibrate if the camera moves, focus changes significantly, or the bed view changes.
- Confirm the calibrated image matches the actual bed before relying on overlay alignment.

---

# Camera Processing

Ray5 Pilot can process camera frames before showing/saving them.

Settings may include:

- Deskew correction.
- Source points.
- Output size.
- Scale.
- Center crop margin.
- Rotation.
- Final size.
- DPI.
- Overlay guides.
- Overlay alignment offsets.

These are configured in:

```text
Settings → Camera
Settings → Camera Processing / Deskew
```

---

## Raw vs Processed Frames

### Raw Frame

The raw frame is the uncorrected camera capture.

Use it to troubleshoot:

- Stream quality.
- Camera focus.
- Camera exposure.
- Whether the camera feed works at all.

### Processed Frame

The processed frame may include:

- Deskew.
- Rotation.
- Scaling.
- Cropping.
- Overlay guide processing.

Use it to troubleshoot:

- Calibration accuracy.
- Overlay alignment.
- Bed reference accuracy.

---

# Timelapse and Camera

Ray5 Pilot timelapse can use camera frames.

Timelapse settings are separate from normal live video, but both can depend on the camera pipeline.

Timelapse may use:

```text
frame_source: raw
frame_source: processed
```

The Status card can now show Timelapse state:

```text
Disabled
Idle
Armed
Running
Paused
Saving
Error
—
```

The Timelapse card manages timelapse files and playback.

---

## Timelapse Playback in Video Area

Ray5 Pilot can use the main Video / Camera area for timelapse playback.

When playing a timelapse:

- Live camera video may be disabled.
- The video frame may show the selected timelapse video.
- Live video remains disabled until manually re-enabled.
- When playback ends or errors, the video frame should return to a placeholder state.

This behavior prevents live video and timelapse playback from competing for the same visual area.

---

# System Check and Camera Health

The Status card System Check includes camera-related health items.

Common camera checks:

| Check | Meaning |
|---|---|
| Camera URL configured | A stream/snapshot URL is configured |
| Camera test passed | Ray5 Pilot recently confirmed a real camera operation |

Camera should only be marked working after backend-confirmed operations such as:

- successful camera test
- successful snapshot
- successful live stream frame read
- successful timelapse frame capture

The browser loading a placeholder image should not count as a working camera.

---

# Common Video / Camera Problems

## No Stream Configured

Meaning:

```text
Ray5 Pilot does not have a camera stream URL configured.
```

Fix:

```text
Settings → Camera → Stream URL
```

Add the correct stream URL for your camera.

---

## Video Disabled

Meaning:

```text
Live video is disabled in Ray5 Pilot.
```

Fix:

- Click **Enable Video** if available.
- Check camera settings.
- Confirm camera is enabled.

---

## Open Video Does Nothing

Possible causes:

- Browser blocked the popup.
- Camera/video is disabled.
- No stream URL is configured.
- Browser security settings blocked the new window.
- The pop-out route opened but the stream failed.

Fix:

- Allow popups for Ray5 Pilot.
- Confirm the camera stream works in the main card.
- Confirm the stream URL is correct.
- Check the Live Console for camera errors.

---

## Popup Blocked

If you see:

```text
Popup blocked. Allow popups to use Open Video.
```

allow popups for your Ray5 Pilot page.

Most browsers show a popup-block icon near the address bar.

---

## Snapshot Fails

Possible causes:

- Camera URL is wrong.
- Camera is offline.
- RTSP stream requires credentials.
- Capture method is not compatible.
- ffmpeg is missing or not available.
- Camera is already in use.
- Network issue.

Fix:

- Test the camera URL directly.
- Check credentials.
- Try a different capture method.
- Confirm ffmpeg is installed if required.
- Check the Live Console.

---

## Open Latest / Open Raw Says Nothing Is Available

Meaning:

```text
No snapshot has been captured yet.
```

Fix:

- Click **Take Snapshot**.
- Confirm the snapshot succeeds.
- Try Open Latest or Open Raw again.

---

## Processed Snapshot Looks Wrong

Possible causes:

- Deskew source points are wrong.
- Rotation setting is wrong.
- Scale or crop settings are wrong.
- Overlay alignment offsets are wrong.
- Camera moved after calibration.

Fix:

- Open Raw to confirm the original frame.
- Revisit camera calibration.
- Check deskew/output size settings.
- Reset processing temporarily to compare raw vs processed.

---

## Camera View Is Delayed or Frozen

Possible causes:

- Camera stream latency.
- Weak Wi-Fi.
- RTSP buffering.
- Camera overload.
- Browser issue.
- Network congestion.
- Ray5 Pilot temporarily busy with upload/write operations.

Fix:

- Refresh the browser.
- Disable and re-enable video.
- Try Open Video.
- Confirm the camera stream in another player.
- Reduce camera resolution/bitrate if possible.
- Use wired network where possible.
- Avoid running multiple viewers against a weak camera.

---

## Status Shows Uploading / Busy While Video Is Open

This is expected during large Upload, Upload+Run, or SD Upload operations.

It means Ray5 Pilot is handling an expected Ray5 SD write/upload busy period.

It does not necessarily mean the camera failed.

If video pauses during a large upload, wait until upload/write finishes and the Ray5 returns to normal status.

---

# Recommended Camera Setup Steps

1. Mount the camera so it cannot move.
2. Confirm the camera stream works outside Ray5 Pilot.
3. Enter the camera stream URL in Settings.
4. Enable video.
5. Test camera.
6. Take a raw snapshot.
7. Take a processed snapshot.
8. Calibrate overlay if using bed alignment.
9. Confirm Open Video works.
10. Confirm snapshots and timelapse work if needed.

---

# Good Working State

A healthy camera/video setup should have:

```text
Camera URL configured: Yes
Camera test passed: Yes
Video card showing live video or a valid snapshot
Open Video opens the separate view
Take Snapshot succeeds
Open Latest works after a snapshot
Open Raw works after a snapshot
```

If using timelapse:

```text
Timelapse: Idle when ready
Timelapse: Armed after job start request
Timelapse: Running during capture
Timelapse: Saving while stopping/building
```

---

# Summary

Use the Video / Camera card to view the laser bed, capture snapshots, open a larger video window, and support camera calibration/timelapse workflows.

Key v1.1.6 wording:

```text
Open Video
```

replaces the older:

```text
Pop Out Video
```

The function is the same, but the new label is clearer.

If video, snapshot, or Open Video behavior is not working, check:

- camera URL
- camera enabled setting
- stream credentials
- browser popup permissions
- capture method
- network quality
- Live Console logs
- System Check camera status
