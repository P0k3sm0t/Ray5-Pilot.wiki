# Using Ray5 Pilot With Different Laser Software Workflows

Ray5 Pilot can fit into several laser software workflows depending on how your design software exports or sends G-code.

---

## Common Workflow Types

### Save G-code to Watched Folder

Software exports a `.gc` or `.gcode` file to a folder.

Ray5 Pilot watches that folder and imports the job.

Best for:

- Software that exports G-code but does not connect directly to Ray5
- Offline job preparation
- Review-before-upload workflows

### Manual Import

You manually choose/import a G-code file into Ray5 Pilot.

Best for:

- Occasional jobs
- Testing files
- Using files from multiple software packages

### Upload Only

Ray5 Pilot uploads the job to the SD card but does not run it.

Best for:

- Starting from the Ray5 screen
- Storing files on SD
- Verifying uploads

### Upload + Run

Ray5 Pilot uploads and starts the job.

Best for:

- Controlled workflows where placement and safety are already verified

---

## LightBurn Bridge Testing

Ray5 Pilot is separate from the LightBurn bridge, but the Ray5 emulator can help test both systems.

Use the emulator when testing:

- GRBL handshake behavior
- Framing
- Live job stream capture
- Upload-only workflows
- Upload-and-run workflows

---

## Recommended Safe Workflow

For a new file:

1. Export/save G-code.
2. Import into Ray5 Pilot.
3. Frame.
4. Verify material placement.
5. Upload only.
6. Start from Ray5 screen or use Upload + Run after confidence is established.

---

## Avoid Running Unknown G-code

Do not run G-code that came from unknown sources or software profiles without checking it.

Ray5 Pilot includes safety scanning, but it cannot guarantee every unsafe file will be detected.
