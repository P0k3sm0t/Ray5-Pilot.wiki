# Video / Camera Card Guide

The Camera card shows the live camera/video feed and provides controls for snapshots, folders, pop-out video, and camera availability.

---

## Supported Feed Types

Ray5 Pilot can proxy camera feeds such as:

- RTSP camera streams
- HTTP camera feeds
- Static images or snapshots depending on configuration

---

## Camera Controls

The Camera card can include controls such as:

- Reload camera
- Test camera
- Calibrate overlay
- Take snapshot
- Open folder
- Open latest
- Open raw
- Enable/Disable video
- Full-size pop-out window

Actual controls depend on configuration and installed features.

---

## Enable / Disable Video

The Enable/Disable Video button lets you turn live video preview on or off.

When video is disabled, Ray5 Pilot can show a placeholder/static view instead of continuously requesting the stream.

This helps reduce stale or duplicate camera stream requests.

---

## Pop-Out Video

The full-size pop-out window opens the live camera feed in a separate window.

Use this when aligning material or watching the camera while using another Ray5 Pilot page.

---

## Snapshots

Snapshots can be used for:

- Material alignment
- Overlay calibration
- Record keeping
- Comparing camera and bed coordinates

---

## Troubleshooting Camera Issues

If the camera does not load:

1. Confirm the camera URL in Settings.
2. Test the URL in a browser or media player.
3. Check whether the camera requires authentication.
4. Disable and re-enable video.
5. Reload camera.
6. Check logs for stream errors.

If using RTSP, make sure required dependencies are installed and the stream is reachable from the Ray5 Pilot computer.
