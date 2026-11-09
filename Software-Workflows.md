# Software Workflows

Ray5 Pilot works best as the controller/manager after your design software has generated laser G-code.

## Typical workflow with LightBurn or LaserGRBL

1. Create the design.
2. Set the correct laser device/profile in your design software.
3. Export GRBL-compatible laser G-code.
4. Import or copy the file into Ray5 Pilot.
5. Upload to SD.
6. Frame the local imported job, or use the SD Frame action after it successfully reads the selected machine file.
7. Run from SD.

## Why SD workflow is recommended

Running from SD avoids the jitter and timing problems that can happen when streaming long jobs live over a network path.

Ray5 Pilot is designed around upload, SD file management, framing, and start/control workflows.

Pilot is not the separate LightBurn TCP/virtual-COM bridge. Do not send Tibbo/raw GRBL traffic to Pilot's browser server or Ray5 HTTP port 8848. Configure only the HTTP/WebSocket upstream in Pilot; use the separate bridge project if you need serial/TCP emulation.

## Overlay workflow

1. Calibrate the camera overlay.
2. Take a Dashboard snapshot.
3. Open or drag the latest overlay image into your design software.
4. Align your artwork to the camera snapshot.
5. Export laser G-code.
6. Import/upload/run through Ray5 Pilot.

Confirm snapshot dimensions, disable Output for its layer, and lock the image before exporting. A reference image is not part of the engraving. Keep the camera fixed and recheck alignment when material height changes.

## Watched-folder workflow

Set **Settings > Jobs & Files > Imported Jobs** to distinct watched/imported directories. Export `.gcode`, `.gc`, or `.nc` to the watched folder and wait for stable-file import and safety validation. Check whether deleting the watched source after import is enabled before depending on that folder as an archive.

Use that imported row's **Frame**, then **Upload** to defer running or **Upload + Run** to start intentionally. SD **Start** is for a file already stored on the machine; it is not a local path. These actions remain available in Workspace below the camera and in the wider Jobs & SD Files view.

## Files already on SD (V2.0.0 framing)

Open **Jobs & SD Files > Ray5 SD Files**, refresh while online/Idle, and choose the intended row's **Frame**. Confirm laser-off movement. Pilot must read that actual SD file through `/SD/` or read-only `[ESP221]`, validate it, and calculate safe bounds before moving. It neither uploads/runs the engraving file nor substitutes a local copy. Wait for Idle after framing, then choose **Start** separately when ready. See [SD Card Files](SD-Card-Files); this addition requires V2.0.0 or later.

## Filename tips

Long or unusual filenames can display poorly on the Ray5 screen. Use Settings > Upload options to sanitize or auto-shorten names if needed.

Good filename style:

```text
project_name_001.nc
```

Avoid:

```text
Very Long File Name With Spaces And Special Characters !!!.gcode
```

## Troubleshooting

| Problem | Fix |
|---|---|
| File frames wrong | Check design origin and workspace size |
| Ray5 screen dislikes filename | Enable sanitize or auto-shorten filenames |
| Job is jittery when streamed live | Use SD upload/start workflow |
| Overlay scale wrong in design software | Check snapshot DPI/final size |
| Laser commands are wrong | Verify your design software exports GRBL laser G-code |
