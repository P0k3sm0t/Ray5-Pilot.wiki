# Camera Overlay Configuration and Setup Guide

The camera overlay helps align the camera view with the Ray5 work area.

It is useful for material placement, preview alignment, and transferring snapshots into laser software.

---

## What the Overlay Does

The overlay maps camera image coordinates to the laser bed/workspace.

Settings may include:

- Workspace dimensions
- Source X/Y offsets
- Scaling
- Deskew
- Rotation/post-processing
- Snapshot output options

---

## Basic Setup

1. Mount the camera securely.
2. Make sure the bed and work area are visible.
3. Open the camera card.
4. Use **Calibrate Overlay**.
5. Follow the calibration workflow.
6. Save settings.
7. Test with a simple known-size object or grid.

---

## Source X/Y Offset

Source offset shifts the camera source image before mapping.

Use this when:

- The camera view is slightly shifted
- The bed is visible but not centered
- You need to align the source image with the expected bed origin

---

## Scaling

Scaling adjusts how the camera image maps to the workspace.

Use scaling when:

- The overlay grows/shrinks incorrectly
- Corners align but measurements are off
- A known-size test object does not match

---

## Deskew and Processing

Deskew/post-processing helps correct camera angle and perspective issues.

Use it carefully. Large correction values can distort the image.

---

## Snapshot Workflow

A common workflow:

1. Place material on the bed.
2. Take snapshot.
3. Open latest snapshot.
4. Import or drag the snapshot into laser software.
5. Align artwork to the snapshot.
6. Export/import job back into Ray5 Pilot.

---

## Tips

- Keep the camera fixed.
- Avoid bumping the mount after calibration.
- Use consistent lighting.
- Recalibrate after changing camera position.
- Test with a simple outline before running a real job.
