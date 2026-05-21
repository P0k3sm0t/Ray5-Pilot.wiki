# Timelapse Card Guide

The Timelapse card captures images during jobs and can build timelapse output.

---

## Timelapse Modes

Ray5 Pilot supports:

- Manual timelapse start
- Automatic job-mode timelapse start from Imported Upload + Run
- Automatic job-mode timelapse start from SD Start

Behavior depends on your settings.

---

## Manual Timelapse

Use manual timelapse when you want to capture without tying it to an automatic job start.

Start and stop the timelapse from the Timelapse card.

---

## Job-Mode Timelapse

Job-mode timelapse starts automatically when Ray5 Pilot starts certain jobs.

Useful when using:

- Imported Jobs Upload + Run
- SD Start

---

## Background Stop / Build Handling

Timelapse stop/save/build work is handled in the background so status polling remains responsive.

This helps prevent the UI from freezing while images are processed.

---

## Final Frame Delay

Final frame delay waits briefly after normal job completion before capturing the final frame.

This helps capture a parked-head or completed-job view instead of an image during the last motion segment.

---

## Tips

- Use stable lighting.
- Keep the camera fixed.
- Confirm storage space.
- Test with a short job first.
- Use a reasonable capture interval to avoid too many images.
