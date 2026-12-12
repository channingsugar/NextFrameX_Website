# RGB capture, compositing and inversion

Keep one negative in the holder and photograph it under red, green and blue light in turn. NextFrame combines the three exposures into a TIFF and processes the composite. You can also group files you have already captured.

## Lock the setup

- Connect a supported camera in [tethered capture](14-capture.html). Choose the camera connection mode. Folder watching does not show the RGB capture switch.
- Use manual focus and keep the camera, aperture, ISO and film fixed. Test each light for clipping in its main channel. Camera RAW is recommended.
- Switch the lights yourself. Keep only the requested light on and leave the frame in place until all three shots finish.

## Capture a set

Enable **RGB 光源** in the camera panel. Click the capture button in the app once per row. The channel prompt identifies the next exposure.

| Prompt | Light | After capture |
| --- | --- | --- |
| R | Red only | Wait for import and the G prompt before changing lights |
| G | Green only | Wait for import and the B prompt |
| B | Blue only | Wait for compositing and processing. Advance the film when R returns |

If you used the wrong light, wait for import, turn the RGB switch off and on, then restart that frame at R. You can also keep the good exposures, reshoot the missing channel and group the files manually.

## Combine existing captures

1. Select at least three different source images in the catalog or Develop thumbnails. Right-click and choose **RGB Composite**.
2. Check filenames and thumbnails. Each group needs the same frame under three lights. Use the R, G and B menus to match each source to the light used.
3. Review uncertain assignments and ungrouped files. Add a group manually if necessary. If a neighboring frame slipped in, ungroup it and select the correct files.
4. Confirm the group count and click **RGB Composite**. NextFrame imports a new TIFF and keeps the three sources.

## Check the positive

Open the file with **-RGB-** in its name. Check the negative film type and press **V** to inspect the exposure area and Dmin. Zoom in on edge markings and sharp outlines. If import finished but processing failed, select the composite, hold **A** and choose **Auto Process**.

- **Unusual colors across the frame** — Check channel order and clipping in the main channel of each exposure.
- **Colored outlines** — Check that all three shots show the same frame. Reshoot if the camera, film or focus moved appreciably.
- **One shot with all three lights on** — Follow the [single RAW workflow](03-raw.html). For calibration use [empty RGB exposures](20-light-calibration.html). Keep those files out of composite groups.
