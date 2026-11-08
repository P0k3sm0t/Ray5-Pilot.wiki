# Video and Camera

The Video / Camera card shows the camera stream, controls snapshots, opens the popout video window, and launches overlay calibration.

In the current Dashboard it is titled **Camera & Overlay**. Workspace puts it beside Manual Controls and above the job actions so you can watch framing. **Camera & Alignment** expands the same view. Snapshot controls stay below the feed; connection/video/calibration tools are under **Video & alignment tools**.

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

RTSP cannot be embedded directly in a normal browser. Pilot provides a browser MJPEG proxy; OpenCV is part of `requirements.txt`. RTSP snapshot fallback using ffmpeg also needs the ffmpeg executable on PATH; pip does not install that system executable.

## Video disabled and retention

**Disable Video** stops the preview, not the camera feature. With the camera enabled, snapshots/timelapse can fall back to configured HTTP/ffmpeg/OpenCV capture. An unavailable fallback is shown as a capture error rather than successful stale imagery.

When snapshot history is off, only current outputs are kept after capture. With history on, `keep_last: 0` means unlimited timestamped files. Capture-time history pruning protects the latest processed/raw images. Startup cleanup is separate and can remove old/latest JPG/PNG images before optional startup capture, even when history is unlimited. Keep anything important outside the managed output folder.

HTTP/MJPEG snapshot reads stop at one complete JPEG and have time/size bounds instead of reading an endless stream. A failed camera open is released before retry. Multiple live viewers still open separate camera streams; close unused tabs/popouts if the camera struggles.

## Popout video

Open Video moves the live stream into a separate window. This is useful when you want the camera visible while working in another app.

If the popout is active, the Dashboard video area may show that the stream is popped out.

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
| Open Latest shows old image | Take a new snapshot |
| Overlay is distorted | Recalibrate overlay points |
| Overlay is close but shifted | Use Camera Overlay Alignment settings |
| Timelapse uses wrong view | Change Timelapse image source in Settings |
