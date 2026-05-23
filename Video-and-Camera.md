# Video and Camera

The Video / Camera card shows the camera stream, controls snapshots, opens the popout video window, and launches overlay calibration.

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

The processed image is used for overlay/reference workflows. The raw image is the unprocessed camera frame.

## Processed vs raw

- **Processed** uses deskew, final size, DPI, rotation/processing, and overlay guides when enabled.
- **Raw** is the full camera frame without overlay correction.

## Popout video

Open Video moves the live stream into a separate window. This is useful when you want the camera visible while working in another app.

If the popout is active, the Dashboard video area may show that the stream is popped out.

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
