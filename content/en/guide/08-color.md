# Film Color Grading

Check the analysis range first, then white balance and color cast. If the automatic result looks right, do not rebalance it.

![Compare the white dress, pavement and skin in two versions of the same frame](../assets/media/cast-street-pair.webp)

Start with the shadows in the dress, then compare the pavement and skin. [Follow the correction on this frame](17-remove-color-cast.html).

## Analysis range

Press `V` to show the marks. Check whether the exposure range includes sprocket holes, the holder, a neighboring frame, or a large area of interfering color. Shrink the range or draw it again if it does. For sky, cloud, or snow with no black point, try including a little film base.

## White balance and cast strength

Press `T` to apply automatic temperature and tint. If those settings already have adjustments, this key resets them. On a photo you have edited by hand, make a virtual copy first, then compare automatic, reset, and manual results. Press `W` for the white-balance eyedropper, or adjust global, shadows, midtones, and highlights separately in the white-balance panel.

In Correction, compare the current color cast strength with a lower value and zero. Press **P** to toggle correction. A new cloud estimate needs a network connection.

Sunset, stage light, and warm indoor light should keep an appropriate amount of the light that was there. The goal is not a completely neutral picture.

## Dmin and Dmax

If fog or a cast remains, check that Dmin landed on the film base. Clear it and sample again if needed. When the steps above do nothing, hold `Q`, choose Dmax, and sample the brightest neutral area that has not clipped. The steps are in [Inversion and sampling](07-inversion.html).

## Adjust the DRGB channels {#drag-the-dcmy-waveforms}

Drag the white point in one of the four pads in the inversion panel. Move along one axis first and watch the shadows, midtones and highlights.

| Pad | Horizontal drag | Vertical drag |
| --- | --- | --- |
| D | Overall light or offset | Overall slope or gain |
| R | Red light or offset | Red slope or gain |
| G | Green light or offset | Green slope or gain |
| B | Blue light or offset | Blue slope or gain |

If a gray wall looks green, move the G point horizontally a little. Check a white shirt in the same picture. If the highlights also shifted, try a small vertical adjustment on G. Judge the objects in the picture rather than trying to align the histograms.

## Other color tools

| Tool | Use |
| --- | --- |
| Tone | Exposure, highlights, shadows, whites, and blacks, for the overall light-to-dark shape |
| Curves | Add and drag control points. The master curve sets contrast. RGB channel curves set color |
| Color mixer | Choose red, orange, yellow, green, aqua, blue, purple, or magenta, then adjust hue, saturation, and luminance |
| Color grading | Set a color for shadows, midtones, highlights, or the whole picture, and use blend and balance for the transition |
| LUT | Pick a preset or import a file in the LUT panel, then set its strength. Hold Z for a quick control |
| Local mask | Add and select a mask, then adjust exposure or color inside it. Use feather for the edge |

Press `N` to compare before and after. Press `⌘ Z` to undo the latest change.

## Print, scan LUTs and manual levels

Print and the separate LUT can be combined. Turn off the LUT while choosing print material, then decide whether to add a scan look. Hold **Z** to adjust each strength separately. See [Film and paper prints](23-print.html).

If a known neutral surface still has a cast, hold W to select the DRGB picker and sample it. Use the white-balance picker if needed. Press P to compare cast correction on and off. While enabled, use semicolon and apostrophe to adjust its strength. For residual channel bias, adjust the manual master or RGB black, mid and white handles.
