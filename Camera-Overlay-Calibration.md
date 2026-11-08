# Camera Overlay Calibration

Camera Overlay Calibration maps a fixed camera view to a reference area for placement snapshots. It improves alignment but is not a guarantee of accuracy or a substitute for framing and supervision.

## Open calibration

From Dashboard:

```text
Camera & Overlay > Video & alignment tools > Calibrate Overlay
```

## Calibration buttons

| Button | Use |
|---|---|
| Take Snapshot | Capture a new image from the camera |
| Reload Image | Reload the current calibration image |
| Save Calibration | Save selected calibration points |
| Reset | Clear current point selections |

## Basic process

1. Place a known rectangular/square target on the laser bed.
2. Take a snapshot.
3. Select top-left, top-right, bottom-right, then bottom-left in that order.
4. Save calibration.
5. Take a new Dashboard snapshot.
6. Open Latest and confirm the overlay is square and aligned.

## What calibration affects

Calibration affects processed snapshots used for:

- Overlay/reference image in laser software.
- Timelapse processed image source.
- Camera alignment checks.

It does not change the physical laser, GRBL settings, or the Ray5 controller.

The browser calibration tool and optional `calibrate_camera.py` desktop tool save camera settings in local config. The desktop tool loads `latest_raw.jpg` from the configured `camera.output_dir`, resolved relative to the script folder (default `camera_captures/`); take a fresh snapshot first. In its active OpenCV window, use lowercase **s** to save four points and exit, **r** to reset, or **q/Esc** to quit without saving. This copy does not handle uppercase shortcuts; use the browser tool if window focus/key handling is unreliable. It requires an interactive desktop.

Set rotation, final pixel size, physical overlay size/DPI, and fine alignment under **Settings > Camera & Alignment**. Positive source offsets select farther right/down in the raw image; they are pixel sampling adjustments, not machine movements. Use small changes and recapture. Physical overlay dimensions can determine output DPI, so verify the final millimeter size after import.

## Use in laser software

1. Place material and capture a new snapshot after calibration.
2. Drag `latest.jpg` into the laser software and confirm its physical size/origin.
3. Put the image on a non-output layer, disable Output, and lock it.
4. Position artwork, export laser G-code, and use Pilot's imported-job Frame before starting.

Never engrave the camera reference layer accidentally. A moved camera, changed focus, material height, or lens distortion can invalidate calibration. Copy useful snapshots elsewhere before configured startup cleanup removes them.

## Tips

- Use a flat target that fills a large part of the bed.
- Make sure the camera mount cannot move.
- Recalibrate if the camera is bumped.
- Use overlay guides to make alignment easier.
- Use raw snapshots when troubleshooting camera framing.

## Troubleshooting

| Problem | Fix |
|---|---|
| Processed image is skewed | Re-pick points in the correct order |
| Image is upside down/rotated wrong | Check camera processing settings |
| Burn is shifted but shape is correct | Use Camera Overlay Alignment |
| Overlay size is wrong in software | Check final image size and DPI |
| Calibration page has no image | Test camera and take a snapshot first |
