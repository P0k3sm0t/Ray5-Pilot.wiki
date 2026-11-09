# Camera Overlay Calibration

Camera Overlay Calibration maps a fixed camera view to a reference area for placement snapshots. It improves alignment but is not a guarantee of accuracy or a substitute for framing and supervision.

**V2.0.0 page update:** the browser tool now shares Pilot's header/card styling, responsive image workspace, reference-corner list, processing summary, and clearer capture/save/error feedback. This change does not alter firmware or machine coordinates.

## Open calibration

From Dashboard:

```text
Camera & Overlay > Video & alignment tools > Calibrate Overlay
```

It opens inside the Dashboard. Use **Open In New Window** for the standalone version, or open `/camera/calibration` directly. The existing `/camera-calibration` alias remains supported. Embedded mode omits the duplicate site header; standalone mode includes Dashboard, Settings, GRBL, and ESP32 navigation.

## Calibration buttons

| Button | Use |
|---|---|
| Take Snapshot | Capture a new image from the camera |
| Reload Image | Load the current `latest_raw.jpg`; does not take a new snapshot |
| Save Calibration | Save exactly four draft points and enable deskew in local config |
| Reset | Clear draft point selections only, leaving saved calibration unchanged |

## Basic process

1. Place a known rectangular/square target on the laser bed.
2. Choose **Take Snapshot**, or **Reload Image** if the current raw snapshot is suitable. A missing image shows an empty-state message; capture one before picking points.
3. If replacing existing points, choose **Reset**, then select top-left, top-right, bottom-right, bottom-left. Numbered markers and the reference list show the raw-image pixel coordinates even when the preview is resized.
4. Review the points and current rotation/source-offset/fine-rotation summary. Choose **Save Calibration** and wait for **Calibration points saved**. Picking points or Reset alone does not save; closing/reloading loses unsaved edits.
5. Take a new Dashboard snapshot. Saving points does not automatically replace the existing processed image.
6. Open Latest and confirm the overlay is square and aligned.

## What calibration affects

Calibration affects processed snapshots used for:

- Overlay/reference image in laser software.
- Timelapse processed image source.
- Camera alignment checks.

It does not change the physical laser, GRBL settings, or the Ray5 controller.

The browser save writes `camera.deskew.enabled: true` and the four `camera.deskew.source_points` values through Pilot's guarded config-save path; it preserves the existing output size. Capture/save failures are displayed without claiming success, and the action can be retried. If settings cannot be loaded, resolve the displayed error before attempting calibration.

The browser calibration tool and optional `calibrate_camera.py` desktop tool save camera settings in local config. The desktop tool loads `latest_raw.jpg` from the configured `camera.output_dir`, resolved relative to the script folder (default `camera_captures/`); take a fresh snapshot first. In its active OpenCV window, use lowercase **s** to save four points and exit, **r** to reset, or **q/Esc** to quit without saving. This copy does not handle uppercase shortcuts; use the browser tool if window focus/key handling is unreliable. It requires an interactive desktop.

Set rotation, final pixel size, physical overlay size/DPI, and fine alignment under **Settings > Camera & Alignment**. Positive source offsets select farther right/down in the raw image; they are pixel sampling adjustments, not machine movements. Use small changes and recapture. Physical overlay dimensions can determine output DPI, so verify the final millimeter size after import.

## Use in laser software

1. Place material and capture a new snapshot after calibration.
2. Drag `latest.jpg` into the laser software and confirm its physical size/origin.
3. Put the image on a non-output layer, disable Output, and lock it.
4. Position artwork, export laser G-code, and frame before starting. Imported Jobs Frame uses your local imported file; the [SD Frame](SD-Card-Files) action must successfully retrieve the actual machine SD file first.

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
| Reset did not remove saved points after reopening | Reset clears only draft points; choose four replacement points and Save Calibration to persist changes |
| Points look offset after resizing | They are stored in natural raw-image pixels, not CSS/display pixels; re-pick points if the raw image or camera position changed |
| Save/capture reports failure | Fix the shown error and retry; do not assume the new points or image were saved |
