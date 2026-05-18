# Ray5 Pilot Video / Camera Card Guide

This guide explains the Ray5 Pilot **Video / Camera** card on the Dashboard, including live video, the disabled-video placeholder, pop-out video, timelapse playback, snapshots, and common troubleshooting steps.

The Video / Camera card is used for monitoring the work area, viewing the camera feed, taking snapshots, and playing timelapse videos.

---

## Safety Notice

The camera feed is a visual aid only. It is not a replacement for direct supervision.

Before running a laser job:

- Confirm the machine is physically safe.
- Confirm the laser head path is clear.
- Confirm the material is positioned correctly.
- Confirm the file is correct.
- Keep eye protection, enclosure, ventilation, air assist, and fire safety in place.
- Never leave the laser unattended.

Do not rely on the camera feed alone to determine whether a laser job is safe.

---

## Where the Video / Camera Card Is Located

The Video / Camera card is on the Ray5 Pilot Dashboard.

In the current Dashboard layout, it appears in the middle dashboard row beside:

```text
Status
Manual Controls
```

The card can show:

- Live camera feed
- Disabled-video placeholder
- Timelapse playback
- Timelapse final frame after playback ends
- Pop-out live video placeholder state
- Camera/snapshot messages

---

## What the Video / Camera Card Does

The Video / Camera card is used for:

- Watching the live camera feed
- Enabling or disabling dashboard video preview
- Opening the live camera feed in a pop-out window
- Viewing timelapse playback
- Keeping the final timelapse frame visible after playback ends
- Taking camera snapshots if snapshot controls are available
- Providing a visual reference for overlay/camera workflows

---

## v1.1.2 Stream Lifecycle Notes

Ray5 Pilot now centralizes Dashboard live-video start/stop behavior to reduce duplicate or stale `/camera/stream` requests.

Important behavior:

- Dashboard live video is stopped while live video is popped out.
- Dashboard live video is stopped when timelapse playback controls the Video / Camera card.
- Enable/Disable Video no longer restarts runtime services such as the watched-folder watcher or Ray5 WebSocket/status monitor.
- Camera stream clients are logged with active client counts to help diagnose stale streams.
- Deleted timelapse playback is cleared if the loaded timelapse file is removed.

If camera capture or timelapse frames fail during unstable Wi-Fi or heavy camera use, try disabling Dashboard live video during the job so timelapse capture has less camera-stream contention.

## Live Video Feed

When live video is enabled and configured correctly, the Video / Camera card shows the Ray5 Pilot camera stream.

Ray5 Pilot uses its own camera stream/proxy behavior so the Dashboard does not need to expose direct RTSP credentials in the browser.

The live video source is configured in:

```text
Settings → Camera
```

Common camera source examples:

```text
RTSP camera URL
HTTP snapshot URL
MJPEG stream URL
```

The exact behavior depends on the configured camera type and URL.

---

## Enable / Disable Video

The Dashboard includes an Enable/Disable Video control near the Video / Camera card.

### Enable Video

Use **Enable Video** to start or restore the Dashboard live camera view.

Use this when:

- The placeholder is showing.
- You finished timelapse playback and want live video again.
- You closed a pop-out and want the Dashboard feed restored.
- You changed camera settings and want to reload the feed.

### Disable Video

Use **Disable Video** to stop the Dashboard live preview and show the placeholder.

Use this when:

- You do not need live video.
- You want to reduce browser/network load.
- You are using timelapse playback.
- You are troubleshooting the stream.

Disabling the Dashboard video preview does not delete snapshots or timelapse files.

---

## Disabled-Video Placeholder

When Dashboard video is disabled, not configured, or intentionally hidden, the card shows the normal placeholder image.

The placeholder helps show that the video area is intentionally not displaying live camera video.

Common placeholder states:

```text
Video disabled
No camera configured
Live video popped out
Stream unavailable
```

---
## Pop Out Video

Ray5 Pilot includes a **Pop Out Video** option for the live camera feed.

This opens the live video feed in a separate browser window.

Use Pop Out Video when:

- You want a larger camera view.
- You want to move the live video to another monitor.
- You want to keep the Dashboard controls visible while watching the camera elsewhere.
- You want a resizable live camera window.

---

## Pop Out Video Behavior

Expected behavior:

1. Click **Pop Out Video** on the Dashboard.
2. A separate live video window opens.
3. The Dashboard Video / Camera card switches to the normal placeholder.
4. The pop-out window continues showing the live feed.
5. The main Dashboard remains usable.
6. When the pop-out window is closed, the Dashboard live video is restored if live video was previously active.

This avoids showing two live feeds at the same time.

---

## Pop Out Video Window

The pop-out window is a separate page.

Expected title:

```text
Ray5 Pilot Live Video
```

Typical controls:

```text
Refresh Stream
Close
```

### Refresh Stream

Reloads the live camera stream in the pop-out window.

Use this if:

- The stream freezes.
- The camera reconnects.
- You changed camera/network settings.
- The feed did not load correctly.

### Close

Closes only the pop-out window.

After closing, the Dashboard Video / Camera card should restore live video if it was live before the pop-out was opened.

---

## Pop-Out and Timelapse Playback

The live video pop-out and Dashboard timelapse playback are separate.

If the Dashboard Video / Camera card is playing a timelapse, opening the live video pop-out should not break timelapse playback.

Expected behavior:

```text
Dashboard card = timelapse playback
Pop-out window = live camera feed
```

When the pop-out closes, Ray5 Pilot should not overwrite an active timelapse playback with live video.

---

## Timelapse Playback in the Video / Camera Card

Saved timelapse videos are selected from the **Timelapse** card.

When you click Play on a saved timelapse:

1. Ray5 Pilot disables/pauses the Dashboard live camera view.
2. The selected timelapse plays in the Video / Camera card.
3. The Timelapse card remains available for selection/delete/refresh.
4. Live video does not automatically resume while the timelapse is playing.

---

## Completed Timelapse Playback Behavior

When a timelapse reaches the end, Ray5 Pilot keeps the video visible in the Video / Camera card.

It does not automatically fall back to the placeholder after normal playback end.

The completed timelapse remains visible until:

- live video is re-enabled
- another timelapse is selected/played
- another explicit video/camera action replaces it

This makes it easier to review the final frame or replay/inspect the completed timelapse without losing it immediately.

---

## Playing Another Timelapse

If another timelapse is selected and played:

```text
Current timelapse playback → replaced by selected timelapse
```

The Video / Camera card should update to the newly selected file.

---

## Returning From Timelapse to Live Video

To return from timelapse playback to live video:

1. Click **Enable Video**.
2. The timelapse player is removed/replaced.
3. The live camera feed returns if configured and reachable.

If the camera is disabled or unavailable, the placeholder may remain.

---

## Snapshots

Depending on the current Ray5 Pilot layout, snapshot controls may be available near the Video / Camera card or in related camera/overlay controls.

Snapshots are used for:

- camera overlay setup
- material alignment
- snapshot history
- checking camera framing
- timelapse frame capture support

Common output files:

```text
latest_raw.jpg
latest.jpg
```

### latest_raw.jpg

The raw camera snapshot.

### latest.jpg

The processed overlay image after camera correction/postprocess.

For overlay workflows, `latest.jpg` is usually the file used as the laser software reference image.

---

## Camera Overlay Relationship

The Video / Camera card shows the camera feed, but camera overlay setup is handled through the camera overlay/calibration workflow.

Related guide:

```text
Camera Overlay Configuration and Setup Guide
```

The overlay workflow can include:

- taking snapshots
- calibrating four points
- deskewing/correcting the image
- adjusting source X/Y offsets
- adjusting scale
- using the processed image in laser software

---

## Settings That Affect the Video / Camera Card

Relevant settings are found in:

```text
Settings → Camera
Settings → Camera Processing / Deskew
Settings → Camera Overlay Alignment
Settings → Web UI
```

Common Camera settings:

```text
Camera enabled
Stream URL
Snapshot URL
Camera timeout
Snapshot history
Snapshot filename prefix
```

Common processing settings:

```text
Postprocess enabled
Deskew enabled
Rotation
Scale
Output width
Output height
Source X offset
Source Y offset
Fine rotation
Overlay guides
```

---

## Recommended First Camera Test

1. Open Settings.
2. Configure the camera URL.
3. Save settings.
4. Restart Ray5 Pilot if needed.
5. Open the Dashboard.
6. Click **Enable Video**.
7. Confirm the Video / Camera card shows live video.
8. Click **Pop Out Video**.
9. Confirm the pop-out window opens and shows live video.
10. Close the pop-out.
11. Confirm the Dashboard video returns.

---

## Troubleshooting

### Live Video Does Not Show

Check:

- Camera is enabled in Settings.
- Camera URL is correct.
- Camera is powered on.
- Camera is on the same network.
- Username/password are correct if required.
- RTSP/HTTP stream works outside Ray5 Pilot.
- Ray5 Pilot was restarted after major camera setting changes.

Try:

```text
Disable Video
Enable Video
Refresh browser
Restart Ray5 Pilot
```

---

### Placeholder Shows Instead of Video

This may be normal if:

- video is disabled
- live video is popped out
- camera is not configured
- camera stream failed
- timelapse playback ended and live video has not been re-enabled
- Ray5 Pilot intentionally switched to placeholder

Check the message near the Video / Camera card if present.

---

### Pop Out Video Does Not Open

Possible causes:

- Browser blocked pop-ups.
- Pop-out was opened behind the main window.
- Existing pop-out window is already open.
- Browser security setting blocked it.

Try:

1. Allow pop-ups for `127.0.0.1`.
2. Click Pop Out Video again.
3. Check the taskbar for the pop-out window.
4. Refresh the Dashboard.

---

### Pop-Out Opens But Shows No Video

Check:

- Dashboard live video works.
- Camera settings are correct.
- Camera is reachable.
- Click **Refresh Stream** in the pop-out.
- Close and reopen the pop-out.

---

### Dashboard Video Does Not Return After Closing Pop-Out

Try:

1. Click **Enable Video**.
2. Refresh the Dashboard.
3. Open and close the pop-out again.
4. Restart Ray5 Pilot if the state appears stuck.

The expected behavior is that Dashboard video returns after the pop-out closes if live video was active before popping out.

---

### Timelapse Replaces Camera Feed

This is expected when you play a saved timelapse.

To return to live camera:

```text
Click Enable Video
```

---

### Timelapse Disappears After Playback

Current expected behavior is that completed timelapse playback remains visible after playback ends.

If it falls back to the placeholder immediately, refresh Ray5 Pilot and confirm you are running a version that includes completed timelapse playback preservation.

---

### Stream Freezes

Try:

- Refresh Stream in pop-out.
- Disable/Enable Video on Dashboard.
- Refresh the browser.
- Restart Ray5 Pilot.
- Check camera network connection.
- Lower camera stream resolution/bitrate if possible.
- Use a more stable camera URL.

---

## Best Practices

- Use Pop Out Video when you want a larger live view.
- Keep the Dashboard open for controls while using the pop-out window.
- Do not rely on the camera feed alone for safety.
- Use Enable Video to return from timelapse playback to live camera.
- Use Refresh Stream if the pop-out feed freezes.
- Keep camera credentials private.
- Use Ray5 Pilot's proxy/stream routes instead of exposing direct camera URLs in docs/screenshots.
- Test camera behavior before running real jobs.

---

## Summary

The Video / Camera card can show:

```text
Live camera feed
Disabled-video placeholder
Live-video popped-out placeholder
Timelapse playback
Completed timelapse final frame
```

The **Pop Out Video** feature opens the live camera feed in a separate resizable window while the Dashboard stays usable.

The Dashboard card shows the placeholder while the live feed is popped out, then restores live video when the pop-out closes.
