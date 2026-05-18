# Ray5 Pilot Camera Overlay Setup Guide

This page explains how to set up the Ray5 Pilot camera overlay, configure the camera view, adjust X/Y source offsets, adjust scaling, and use the saved overlay image as a reference in laser software.

Ray5 Pilot’s overlay workflow is meant to help with material alignment and job positioning. The camera overlay is a reference aid only. Always verify machine position, work origin, framing, and file output before running a laser job.

---

## What the overlay does

## v1.1.2 Camera / Timelapse Note

Ray5 Pilot's timelapse final frame delay can use the same processed/overlay-style camera pipeline as normal timelapse capture when configured that way.

If camera captures time out during unstable Wi-Fi or heavy camera use, try disabling Dashboard live video while running a timelapse job so the camera source is not being used by multiple consumers.

Ray5 Pilot can take a camera image of the laser bed and turn it into a corrected overlay image. The overlay can be used for:

- Viewing the bed/material area from the dashboard.
- Creating a corrected/deskewed snapshot of the work area.
- Using `latest.jpg` as a reference image in laser software.
- Aligning artwork to material before generating or running a job.

Ray5 Pilot saves two useful image types:

| File | Purpose |
|---|---|
| `latest_raw.jpg` | Raw camera view with no overlay correction. Use this for troubleshooting the camera view. |
| `latest.jpg` | Processed/corrected overlay image. Use this as the reference image in laser software. |

---

## Recommended workflow

1. Mount the camera securely above the Ray5 bed.
2. Configure the camera stream URL in Ray5 Pilot Settings.
3. Test the camera feed.
4. Calibrate the overlay.
5. Take a new snapshot.
6. Inspect `latest.jpg`.
7. Fine tune X/Y source offsets and scale if needed.
8. Import the processed overlay image into your laser software as a non-output reference image.

---

## Camera setup

Open **Settings** and find the camera settings card.

Use a direct camera stream URL. RTSP is usually best for IP cameras, but HTTP/MJPEG feeds may also work.

Example RTSP:

```text
rtsp://USERNAME:PASSWORD@CAMERA_IP:554/stream1
```

Example HTTP/MJPEG:

```text
http://CAMERA_IP/video
http://USERNAME:PASSWORD@CAMERA_IP:8080/video
```

Do not use the camera’s normal browser login page. Ray5 Pilot needs the direct stream or snapshot URL.

After entering the camera URL:

1. Click **Save Settings**.
2. Return to the dashboard.
3. Click **Reload Camera**.
4. Click **Test Camera**.
5. Confirm the camera image appears.

---

## Calibrate the overlay

Use **Calibrate Overlay** from the dashboard camera card.
<a href="https://github.com/user-attachments/assets/91ec5a45-61dc-4196-882d-2795090000a8">
  <img src="https://github.com/user-attachments/assets/91ec5a45-61dc-4196-882d-2795090000a8" width="420" alt="Ray5 Pilot camera overlay calibration demo with centered points">
</a>

General calibration steps:

1. Place a known-size grid, square, place some thing at all 4 corners, or calibration target on the laser bed.
2. Make sure the camera can see the full area you want to use.
3. Open the calibration page.
4. Select the calibration points as accurately as possible.
5. Save calibration.
6. Return to the dashboard.
7. Click **Take Snapshot**.
8. Open **Latest** to inspect the corrected overlay.

The processed image should line up with the real bed/material area. If it is close but slightly shifted or cropped, use the X/Y and scale adjustments below.

---

## Adjusting Source X and Source Y

The Source X/Y offsets move the selected camera source area before Ray5 Pilot applies deskew/correction.

Use small changes first. A good starting adjustment is usually `10 px` or `20 px`.

| Setting | Positive value does this | Negative value does this |
|---|---|---|
| Source X offset px | Samples farther right in the raw camera image | Samples farther left in the raw camera image |
| Source Y offset px | Samples farther down in the raw camera image | Samples farther up in the raw camera image |

### Practical adjustment guide

| Problem you see | Try this |
|---|---|
| Overlay needs more of the right side of the camera view | Increase Source X offset. |
| Overlay needs more of the left side of the camera view | Decrease Source X offset. |
| Overlay needs more of the lower part of the camera view | Increase Source Y offset. |
| Overlay needs more of the upper part of the camera view | Decrease Source Y offset. |
| Offset changes make the image worse | Return the value closer to `0` and adjust in smaller steps. |

After every change:

1. Save Settings.
2. Take a new snapshot.
3. Open **Latest**.
4. Compare the processed overlay to the bed/material position.

---

## Adjusting overlay scale

The scale setting changes how much of the source camera area is used before correction.

Use this when the overlay is close, but the processed image appears slightly too cropped or too zoomed.

General guidance:

| Scale value | Result |
|---|---|
| `1.00` | Default. No scale adjustment. |
| `0.95` | Slightly expands the source area / zooms out. |
| `0.90` | Expands the source area more / zooms out more. |

Recommended process:

1. Start with `1.00`.
2. If the overlay edges are cropped, try `0.95`.
3. If more correction is needed, try `0.90`.
4. Avoid large changes at first.
5. Save Settings and take a new snapshot after each change.

Use X/Y offsets for shifting the source area. Use scale for zoom/crop issues.

---

## Setting real-world overlay size

The processed overlay image must represent the correct real-world size when used in laser software.

In Settings, configure the real-world width/height that `latest.jpg` should represent.

Example:

```text
Overlay width: 390 mm
Overlay height: 360 mm
```

When importing `latest.jpg` into laser software, size the image to match those same dimensions.

If you used a 300 mm calibration grid, set the imported overlay size to match the real calibration size you used.

---

## Using the overlay image in laser software

Use the processed overlay image:

```text
camera_captures/latest.jpg
```

Do not use the raw image unless you are troubleshooting:

```text
camera_captures/latest_raw.jpg
```

Recommended laser software workflow:

1. Open your laser software.
2. Import `latest.jpg`.
3. Set the imported image size to the real-world overlay size.
4. Place it at the correct workspace origin.
5. Put it on a reference/tool layer.
6. Turn **Output** off for that layer.
7. Lock the layer if your software supports locking.
8. Place your artwork/job on top of the reference image.
9. Verify framing before running the job.

### Overlay accuracy preview

<a href="https://github.com/user-attachments/assets/c6f0f90b-7a65-46d2-88ff-bce0b0c6a276">
  <img src="https://github.com/user-attachments/assets/c6f0f90b-7a65-46d2-88ff-bce0b0c6a276" width="520" alt="Ray5 Pilot overlay accuracy preview">
</a>

### Make sure Output is off

Make sure **Output** is not selected for the overlay/reference image layer. If Output is enabled, your laser software may include the reference image in the job.

<a href="https://github.com/user-attachments/assets/a683917f-615b-4a31-be19-4062e4554d1e">
  <img src="https://github.com/user-attachments/assets/a683917f-615b-4a31-be19-4062e4554d1e" width="520" alt="Output disabled reference image example">
</a>

---

## Troubleshooting

| Issue | Likely cause | Fix |
|---|---|---|
| Camera feed does not load | Wrong stream URL, camera offline, bad credentials, unsupported stream | Test the URL, verify credentials, try RTSP stream1 or an HTTP/MJPEG URL. |
| Raw image looks good but processed overlay is wrong | Calibration or correction settings need adjustment | Re-run calibration and take a new snapshot. |
| Overlay is shifted left/right/up/down | Source X/Y offset needs adjustment | Adjust Source X/Y in small 10–20 px steps. |
| Overlay is cropped or zoomed too far in | Scale needs adjustment | Try reducing scale from `1.00` to `0.95` or `0.90`. |
| Changes do not appear | A new snapshot was not taken after saving settings | Save Settings, then click **Take Snapshot** again. |
| The reference image is included in the laser job | Output is enabled for the overlay/reference layer | Turn Output off for the reference layer. |
| Imported image size does not match the bed/material | Overlay width/height does not match the real-world size | Set the image size in laser software to match the configured overlay dimensions. |

---

## Safety notes

- The overlay is a visual alignment aid, not a safety system.
- Always frame or preview the job before running the laser.
- Make sure the reference image layer is not set to output.
- Keep proper laser safety, ventilation, enclosure, and fire protection in place.
- Always supervise the laser while it is operating.
