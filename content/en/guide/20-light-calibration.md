# Light calibration for uneven backlighting and haze

Does the same corner look washed out or tinted on every frame? Remove the film and photograph the light source. Light Correction in NextFrame 2.70 compensates for brightness and color variations that stay fixed in the camera setup.

## Identify the cause

| Symptom | First check |
| --- | --- |
| The same edge looks bright, dark or tinted across unrelated frames | Measure a flat field |
| Haze follows the holder opening and fades when you cover the exposed panel | Mask stray light before taking the calibration shot |
| A halo follows a streetlight in the picture | Check the negative, lens reflections and exposure. A flat field cannot recover clipped detail |

## Capture a white flat field

1. Focus and frame a negative as usual. Lock the camera in place. Note the lens, aperture, light level and holder position.
2. Remove the film. Leave the holder, masks and diffuser in place. Keep the same focus, camera orientation and aspect ratio.
3. Shoot an empty RAW exposure. Leave headroom in every channel, including the brightest area. Check for dust, shadows and reflections before continuing.

## Measure and apply the profile

1. Choose **Add Light Calibration** during setup, or go to **Light & Lens → Light Correction** in Develop and click the sun icon beside Calibration.
2. Choose **White Flat Field → Choose Empty Exposure** and load the file. Name it after the setup, for example “Panel 1 · 60 mm · f/8 · 135”. Click **Measure & Save**.
3. Return to a developed frame. Switch Calibration between Off and your profile. Compare the center and corners of an even sky or wall.
4. Check a second scene. If both improve, set the default light profile in Processing Preferences or choose it for [one batch](22-roll-color.html).

Measure again after changing the lens, aperture, panel position or magnification. If the camera, lens or aspect ratio does not match, check the source files. If dark corners turn bright, switch the profile off and check for previous corrections.

## Using an RGB panel

For a single RAW captured with all three lights on, choose **RGB Lamp Calibration**. Remove the film and take three empty RAW exposures, lighting only red, green and blue in turn. Expose the main channel in each shot well without clipping. Load the files in the matching slots.

If you leave the negative in place and shoot it three times, follow [RGB capture and compositing](24-rgb-capture.html). Empty exposures calibrate the setup. Exposures through the film form the picture.
