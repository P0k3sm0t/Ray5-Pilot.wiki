# Video and Camera

The Video / Camera card shows the camera stream, controls snapshots, opens the popout video window, and launches overlay calibration.

In the current Dashboard it is titled **Camera & Overlay**. Workspace puts it beside Manual Controls and above the job actions so you can watch framing. **Camera & Alignment** expands the same view. Snapshot controls stay below the feed; connection/video/calibration tools are under **Video & alignment tools**.

**V2.0.0 additions:** the pop-out and browser calibration pages now match Pilot's site styling and adapt to narrow screens. These changes are available in V2.0.0 and later. Camera capture/processing settings and machine controls are unchanged.

## Buttons

| Button | Use |
|---|---|
| Reload Camera | Reload the video stream |
| Test Camera | Test whether Ray5 Pilot can reach the configured camera URL |
| Calibrate Overlay | Open Camera Overlay Calibration |
| Open Video | Open the camera stream in a popout window |
| Disable/Enable Video | Stop or resume live video on the Dashboard |
| Take Snapshot | Capture latest processed and raw snapshot |
| Open Folder | Open the snapshot folder |
| Open Latest | Open the latest processed overlay image |
| Open Raw | Open the latest raw camera image |

## Snapshot files

Ray5 Pilot normally keeps current snapshot outputs such as:

```text
latest.jpg
latest_raw.jpg
```

The default folder is `camera_captures/`; use **Open Folder** or **Settings > Camera & Alignment > Snapshots & History** to locate/change it. Raw preserves the full camera view, but it is saved as JPEG, not guaranteed byte-identical to the camera stream.

The processed image is used for overlay/reference workflows. The raw image is the unprocessed camera frame.

When the live preview is active, Ray5 Pilot tries to save snapshots from the latest live preview frame first. This avoids opening a second camera/RTSP connection just to take a still image. If no fresh live frame is available, Ray5 Pilot falls back to the configured camera capture method.

## Processed vs raw

- **Processed** uses deskew, final size, DPI, rotation/processing, and overlay guides when enabled.
- **Raw** is the full camera frame without overlay correction.

Processing can include perspective deskew, source offsets, scale/crop, rotation, final sizing, guide lines, fine alignment, and DPI metadata. The configured physical overlay dimensions are used to derive DPI when available; check the imported width/height in your laser software. It is a placement reference, not a calibrated motion or safety sensor.

RTSP cannot be embedded directly in a normal browser. Pilot provides a browser MJPEG proxy using OpenCV. In V2.0.1, the launcher installs `imageio-ffmpeg` for configured FFmpeg snapshot fallback and MP4 encoding. On supported platforms it supplies the executable; system FFmpeg on PATH is a fallback.

## Video disabled and retention

**Disable Video** stops the preview, not the camera feature. With the camera enabled, snapshots/timelapse can fall back to configured HTTP/FFmpeg/OpenCV capture. An unavailable fallback is shown as a capture error rather than successful stale imagery. Playing a saved video does not change the saved preview setting. See [Timelapse](Timelapse) for playback and recovery.

When snapshot history is off, only current outputs are kept after capture. With history on, `keep_last: 0` means unlimited timestamped files. Capture-time history pruning protects the latest processed/raw images. Startup cleanup is separate and can remove old/latest JPG/PNG images before optional startup capture, even when history is unlimited. Keep anything important outside the managed output folder.

HTTP/MJPEG snapshot reads stop at one complete JPEG and have time/size bounds instead of reading an endless stream. Failed camera opens are released before retry; RTSP open/read calls have five-second timeouts. In V2.0.0, Dashboard/pop-out viewers of the same source share one reader and a bounded latest-frame publisher, with a brief idle grace period during handoff. Timelapse uses that cache first. External viewers or separately configured sources still consume extra connections.

Failed capture/processing preserves the last good current images. Raw and processed files are staged before publication; each file replacement is atomic, not a transaction spanning both files. Capture-time cleanup runs only after success when enabled. Startup cleanup remains separate and can remove images as configured.

## Popout video

Open Video moves the live stream into a separate window. This is useful when you want the camera visible while working in another app.

The updated `/camera/popout` page has site navigation, a proportional video area, and a status badge for Connecting, Live, or unavailable/disabled. **Refresh Stream** retries the preview. **Back to Dashboard** opens the machine-control page; the pop-out itself is view-only. **Close** or Esc requests closing the window; if a manually opened tab cannot be closed by the browser script, close it normally.

If the popout is active, the Dashboard video area may show that the stream is popped out. Closing a Dashboard-launched pop-out allows the Dashboard preview to return. Leaving the page releases its stream, and restoring it through browser history reconnects it. If unavailable, check video enablement and camera settings before retrying; the badge does not prove the laser itself is safe or online.

Moving the preview into the pop-out does not intentionally stop timelapse. The shared reader keeps supplying the live-frame cache, and a successful recording frame clears a transient earlier error. A real-camera handoff test used one reader, saved four temporary frames, and built an MP4 without machine commands. This does not guarantee availability for every camera/network condition.

Use the Dashboard's **Stop Job** and other machine controls while framing. A video feed is not a substitute for supervising the actual laser.

## Browser calibration page (V2.0.0)

**Calibrate Overlay** opens the embedded tool, with an option to open a separate window. `/camera/calibration` and `/camera-calibration` use the same page. Standalone mode has the shared header/navigation; embedded mode hides duplicate navigation.

The image workspace shows a helpful missing-image state, snapshot/reload/save/reset controls, and numbered reference corners with raw-image coordinates. The processing summary shows current rotation, source offsets, and fine rotation. Click points in top-left, top-right, bottom-right, bottom-left order; **Reset** clears only the draft, and **Save Calibration** writes it to local config. After saving, capture a new snapshot to inspect the corrected output. See [Camera Overlay Calibration](Camera-Overlay-Calibration) for the full procedure.

## Cross-platform notes

Opening the snapshot folder uses the operating system's normal file/folder opener:

- Windows: Explorer / `os.startfile` behavior.
- macOS: `open`.
- Linux: `xdg-open`.

If **Open Folder** does not work on Linux, confirm `xdg-open` is installed and that you are running a desktop environment that can open folders.

RTSP camera URLs are kept exactly as entered in Settings. Ray5 Pilot handles ffmpeg fallback at runtime and masks camera credentials in logs where possible. Do not share full camera URLs or unredacted logs publicly.

## Troubleshooting

| Problem | Fix |
|---|---|
| Camera unavailable | Check camera URL in Settings |
| Test Camera fails | Confirm camera is powered and reachable in a browser/VLC |
| Video disabled | Click Enable Video |
| Pop-out unavailable | Check Enable Video/camera connectivity, then use Refresh Stream; close unused viewers |
| Calibration has no image | Take Snapshot or Reload Image to load `latest_raw.jpg` |
| Calibration save failed | Read the displayed error, retry, and confirm success before closing; reloading discards unsaved points |
| Open Latest shows old image | Take a new snapshot |
| Overlay is distorted | Recalibrate overlay points |
| Overlay is close but shifted | Use Camera Overlay Alignment settings |
| Timelapse uses wrong view | Change Timelapse image source in Settings |
