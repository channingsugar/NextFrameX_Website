# What happens when you import camera-scanned RAW negatives?

In 2.70, Better color starts with V4 and Film Print. Check Auto process in Processing Preferences before import. Keep current settings preserves your previous choices.

## What Auto Process does

1. **Crop and straighten.** The crop preference keeps or removes the film border. Choose Don’t crop to compose later.
2. **Find the exposure area.** It selects the picture area for exposure analysis, excluding the holder, sprocket holes and adjacent frames.
3. **Sample the film base (Dmin).** It looks for a clear, unexposed patch of film. The color and density of this patch provide a reference for inversion.
4. **Invert the negative.** It uses the base sample and exposure area to produce a positive and applies your chosen color mode.
5. **Check sprocket holes.** If the border is retained and automatic fill is enabled, inspect the edge markings and [adjust detection](09-finishing.html) as needed.

## Run processing again

Select a representative frame and check the [algorithm](07-inversion.html#v4) and [film reference](21-chart-reference.html). Hold **A**, point to **Auto Process** and release. To change only the analysis area, choose **Exposure Range** and keep your crop.

Check [light calibration](20-light-calibration.html) on a sky or wall before starting a roll. Select multiple images and follow [the roll workflow](22-roll-color.html) to choose shared or individual analysis.
