# retouch: change history

What changed in each version, newest first. Each entry gives the version, the date and time it was released (Singapore time, 24-hour) and what changed. Why each change was made, and what Gary's runs on the Pixel showed, is in CLAUDE.md.

## v0.15.4, 24/12/26 0910 hrs
- Cut out with the Blur background: the blur is now made from the background alone, so the subject's own colours no longer glow round its edge. A part painted away shows blurred background too.

## v0.15.3, 24/12/26 0818 hrs
- Batch photos: when there are more than 10 files or 50 MB, the most Chrome shares at once, the share button offers them in groups from the start (Share 1 to 10, then Share 11 to 14). Before, Share all failed on the first tap and only then offered groups, and ten large photos over 50 MB together were refused.
- Notes: Gary's Pixel runs of batch photos (v0.15.0), the clearer brush buttons (v0.15.1) and v0.15.2 are recorded in CLAUDE.md.

## v0.15.2, 24/12/26 0332 hrs
- File check is gone from the start screen. It was there to test whether retouch could save over a photo, which Save over original now does, and it wrote over real photos. Save over original works as before.
- Video check stays.

## v0.15.1, 24/12/26 0116 hrs
- Cut out and Smooth skin: the brush buttons now say what they do (Result, Paint keep, Paint remove; Result, Paint add, Paint remove), each paint button has its own caption on the photo, and tapping the tick with a paint button picked but nothing painted says that the paint changed nothing.

## v0.15.0, 24/12/26 0015 hrs
- Batch photos: pick or share several photos at once (up to 50) and one sheet runs the same settings on all of them: shape (crop to a ratio or add a canvas), size, the six Adjust sliders, skin smoothing and the format. Share all or Download all keeps the results, each named after its photo and with its metadata stripped. Before, picking several photos opened only the first.
- A Batch photos button on the start screen.
- Notes: Gary's Pixel result for v0.14.1 (refit on open) is recorded in CLAUDE.md.

## v0.14.1, 23/12/26 2252 hrs
- Every tool opens on the whole photo, fitted, as it does after closing one, even when the photo was zoomed or panned before. Before, a sheet could open over a photo that was off-centre and cut off.
- Notes: Gary's Pixel runs of Adjust (v0.14.0) are recorded in CLAUDE.md, with his speed result and the Highlights check.

## v0.14.0, 03/12/26 1320 hrs
- Adjust, a new photo tool for light and colour: Exposure, Contrast, Highlights, Shadows, Warmth and Saturation sliders, shown on the photo as you slide. Highlights and Shadows go by the light of the area round each pixel, so detail keeps its contrast and edges get no halo. Tap a slider's name to set it back to 0.
- Notes: the v0.13.0 Save over run on the Pixel is recorded.

## v0.13.0, 03/12/26 1001 hrs
- Save over original: open a photo with Open to save over (the Files picker), and Export can write the edit over it after a confirm step, keeping only its date and time taken. It checks the file afterwards and puts the original back by itself if the check fails; Undo puts it back while retouch stays open.
- Notes: the stripped-save run on the Pixel and the Files sort order are recorded.

## v0.12.2, 03/12/26 0301 hrs
- File check: Write stripped saves a picked photo over itself the way an export would (encoded again, details removed), so you can see what Google Photos makes of it, and Put back restores the original byte for byte.
- Notes: the File check's runs on the Pixel (a screenshot and a camera photo) are recorded.

## v0.12.1, 03/12/26 0119 hrs
- File check on the start screen: finds out whether this phone lets retouch save over a photo instead of making a copy, by writing a picked photo's own bytes back over it unchanged and reading it again.
- Long values in the check lists wrap inside their row.

## v0.12.0, 03/12/26 0021 hrs
- Video export: a Small window button while a re-encode runs, showing the progress in a floating window so you can use other apps (a trial).
- The export sheet says what was done each time you were away from retouch during an export.
- Video check: a Small window line saying whether this phone offers floating windows.

## v0.11.2, 02/12/26 2210 hrs
- Video Skin exports faster: the skin model looks at about 7 frames a second instead of every frame, and runs on the graphics chip, falling back to the CPU where it cannot.
- Video check: the skin model is timed on the CPU and on the graphics chip.
- Notes: the v0.11.1 lock fix confirmed on the Pixel, and what happens when the app is closed during an export.

## v0.11.1, 05/11/26 2118 hrs
- Video export keeps the screen on while it runs.
- An export that stops while the phone is locked starts again by itself when you come back, instead of sitting still.
- Notes and tests since v0.11.0: the change history (this file) and its check, the tests run on the Windows rig, the Pixel notes from V2 and V3 added to the project notes.

## v0.11.0, 30/10/26 1827 hrs, V4
- Video: skin smoothing on every frame, and the filter runs on the graphics chip.

## v0.10.0, 30/10/26 1717 hrs, V3
- Video: Size (long edge and frame rate) and Canvas tools.

## v0.9.3, 30/10/26 1614 hrs
- The page height comes from the window, not 100dvh, so the layout is right after an update reload.

## v0.9.2, 30/10/26 1607 hrs
- Version bump only, to trigger an update on the Pixel.

## v0.9.1, 30/10/26 1225 hrs
- Video: offers an exact cut when a split or trim start would snap far from where it was asked.

## v0.9.0, 30/10/26 1105 hrs, V2
- Video: cut and join clips, with an H.264 re-encode when the clips differ.

## v0.8.0, 30/10/26 0111 hrs, V1
- Video: video check, open, trim, sound and lossless export.
- The video check from the empty screen shows no edit count in the strip.
- Undo and redo of video edits have their own wording.

## v0.7.0, 26/10/26 2352 hrs
- Cut out: removes any background, picking the subject by itself.

## v0.6.2, 26/10/26 2022 hrs
- Cut out: says "No person found" on a photo with no one in it.

## v0.6.1, 24/10/26 1616 hrs
- Edit counter in words, a HOLD label, and a quieter empty screen.

## v0.6.0, 24/10/26 1431 hrs
- Darkroom UI: retouch's own dark style, decluttered sheets and a new icon.

## v0.5.2, 24/10/26 1120 hrs
- Spot eraser: heals from nearby skin instead of a smooth fill.

## v0.5.1, 24/10/26 1025 hrs
- Spot eraser: large fills no longer burst into black and white rays.

## v0.5.0, 24/10/26 0142 hrs, Phase 5
- Spot eraser: core, sheet and tests.

## v0.4.0, 24/10/26 0029 hrs, Phase 4
- Smooth skin, with strength, texture and a brush; the mask brush is shared with Cut out.

## v0.3.0, 23/10/26 2313 hrs, Phase 3
- Remove background, with a refine brush.

## v0.2.1, 23/10/26 2148 hrs
- Text: new boxes start empty, with the cursor in the field.

## v0.2.0, 11/10/26 1249 hrs, Phase 2
- Text boxes, kept editable until export.

## v0.1.0, 10/10/26 0524 hrs, Phase 1
- Shell, installable app (PWA), share target, open and export, crop, resize and add canvas.

## Brief, 10/10/26 0446 hrs
- CLAUDE.md build brief and .gitignore.
