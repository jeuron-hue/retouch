# retouch

A small photo and video editor for an Android phone, installed from this site as an app (PWA). Built for one person's use.

Open it at jeuron-hue.github.io/retouch, then use Chrome's menu, "Add to home screen" or "Install app".

## Photos and videos never leave the phone

- Every edit runs in the browser on the phone. There is no server, no upload, no analytics.
- The page carries a Content-Security-Policy that only lets it talk to its own site, so the browser itself blocks any attempt to send data elsewhere.
- Fonts are stored in this repository (all under the SIL Open Font License; licence files sit beside them in vendor/fonts/). After the first visit the app works with no network at all.
- Background removal and skin smoothing run Google's MediaPipe (version 0.10.35) on the phone, in WebAssembly, with its selfie multiclass model and, for objects, its tap-to-select (MagicTouch) model. All of it is stored in this repository (Apache License 2.0; the licence text is in vendor/mediapipe/). Newer MediaPipe releases (1.0 onwards) carry code that sends usage logs to Google, so retouch stays on 0.10.35, and a test fails if logging code ever appears in the vendored files.
- The first visit downloads about 34 MB extra for the models and their runtime. App updates do not download it again; only a new MediaPipe version would.
- Video is read and written with Mediabunny (version 1.61.6, Mozilla Public License 2.0; the licence text is in vendor/mediabunny/, and its source is in the npm package and the Vanilagy/mediabunny repository on GitHub). It is stored in this repository too. It contains readers for web addresses and streaming playlists; retouch never uses them, a test makes sure, and the page's Content-Security-Policy would block them anyway.
- Exports are re-encoded and stripped of EXIF, XMP, IPTC, GPS and text chunks, then checked again before they are saved or shared. The one exception is Save over original, which keeps the photo's date and time taken and nothing else.
- Video exports are new MP4 files that carry only the picture and the sound: no location, no camera make or model, no XMP, and every date in the file set to zero. The file is checked again before it is saved or shared.

## What it does

- Open JPEG, PNG, WebP and AVIF, or share a photo to retouch from Google Photos. RAW files are not supported; if Chrome cannot decode a file (some HEIC photos), retouch says so.
- Photos up to 12.5 MP (a Pixel's default 4080 × 3072) are edited at full size. Larger photos, such as 50 MP mode, are scaled down to that limit on open, with a notice.
- Crop: free or locked ratio (1:1, 4:5, 1.91:1, 9:16, 3:4, original), rotate 90°, flip, straighten.
- Resize by long edge, or the "Instagram 1080 wide" preset.
- Add canvas: pad the photo out to a ratio without cropping, filled with a colour, a blurred copy of the photo, or transparency. Drag the photo to place it in the frame.
- Text: as many text boxes as you like. Drag to move, pinch (or drag the round handle) to resize and turn. Four fonts (Source Sans 3, Playfair Display, Bebas Neue, Caveat), size, colour, alignment, outline and shadow. Text stays editable until export, including after undo and redo.
- Text follows the photo through later crops, resizes and added canvas. A box that ends up outside a crop is removed, and undo brings it back.
- Remove background: picks the subject by itself and says what it picked. A person if there is one; otherwise, if the border is mostly one colour (a logo, a banner, a product on card), that colour is taken away, holes in letters included, with no coloured fringe; otherwise the object in the middle, or the thing the model noticed (a bag, a cat). Tap the photo to pick a different subject. The cut snaps to the photo's own edges, and goes on transparency, a colour, or a blurred copy of the photo. Feather softens the edge. A Paint keep and Paint remove brush fixes the rest: drag a finger over the parts to change; red shows what will be cut away. Two fingers zoom and move while brushing. Transparent results export as PNG.
- Smooth skin: the same model finds face and body skin, and an edge-preserving filter evens out tone and small spots there while eyebrows, lashes and lip lines stay sharp. Strength sets how much; Texture puts the skin's fine grain back so it does not look plastic. A Paint add and Paint remove brush changes where it applies: drag a finger over the parts to change; blue shows the area. The filter is sized from the face, so a full-length photo is treated like a close-up.
- Spot eraser: tap a blemish or a dust spot, or brush along a scratch, and it is healed from skin nearby, the way a healing brush works. retouch looks round the spot for a patch whose surroundings match (so wrinkles line up) and that has no mark of its own, copies its texture in, and blends the colour so there is no seam. With no room for a patch (against the frame edge) it falls back to fast marching inpainting with the skin's grain added. All written for retouch; no extra library. Each spot is healed the moment you lift your finger; Undo stroke takes the last one back.
- Adjust: light and colour, with six sliders. Exposure (2 stops either way) brightens or darkens the whole photo; brightening rolls off towards white instead of clipping. Contrast. Highlights and Shadows bring bright areas down and lift dark ones, judged from the light of the area round each pixel rather than the pixel itself, so fine detail and skin texture keep their contrast and edges get no halo. Warmth moves the colour towards amber or blue without changing the brightness. Saturation, down to black and white. The photo shows each change as you slide; tap a slider's name to set it back to 0. Each Apply is one undo step.
- Batch: pick or share several photos (up to 50), or tap Batch photos, and one sheet runs the same settings on all of them: keep the shape, crop to a ratio (centred) or add a canvas (white, black or blurred) to it, a size (full, 2560, 1920 or 1280 on the long edge, or 1080 wide; never larger), the six Adjust sliders, skin smoothing (found on each photo by itself) and the format. The stage shows one photo at a time with the settings on it; the arrows step through them. The tick runs the batch at full size, then Share all sends every file in one go (ten at a time where the phone will not take more) and Download all saves them. Each file keeps the photo's name with -retouch added, and has its metadata stripped. Spot, Text and the brushes are for single photos only.
- Undo and redo (the last 10 steps; the original is always kept). Hold the half-circle button to compare with before.
- Dark only, in a darkroom style: a neutral near-black surround so colour and skin tones are judged fairly, and one amber accent. Interface fonts are Barlow Semi Condensed and IBM Plex Mono.
- Export as JPEG, PNG or WebP. Share straight to another app (Instagram) or download. Anything with transparent areas exports as PNG.
- Save over original: open a photo with Open to save over (the Files picker, the only one that lets retouch write back), edit it, and Export offers Save over original beside Share and Download. After a confirm step it writes the edit over the photo in the same format, keeping only the date and time it was taken (so Google Photos keeps it in its place) and stripping everything else: camera details, place, Ultra HDR and Content Credentials go. It reads the file back to check it; if it does not match, the original goes back by itself. Undo puts the original back while retouch stays open; Google Photos cannot undo it. Not offered for a photo opened scaled down, or for a JPEG edit with transparent areas.

### Video

- Open MP4, MOV or WebM videos, from the Open button or by sharing a video to retouch from Google Photos. Pick or share several videos at once and they open joined end to end. The top bar shows the size and length; Chrome's own player plays it.
- Trim: drag the start and end on the bar, or play to a point and tap Start here or End here. With several pieces, Trim works on the one picked in Cut. Undo and redo work as for photos.
- Cut and join: the Cut sheet shows the video as a row of pieces. Split cuts the piece under the playhead in two; Delete drops the picked piece (split either side of a part, then delete it, to cut out the middle); Earlier and Later change the order; Add puts more videos after the picked piece. Tap a piece to pick it.
- Exact cuts: when Split or Trim's Start here would snap back more than half a second to reach a keyframe (some videos saved by other apps have keyframes 4 s apart), the sheet offers to cut exactly at the playhead instead. That piece can no longer be copied, so the export is re-encoded to H.264, with the same warnings as a join.
- Size: make the video smaller, by long edge (2560, 1920, 1280, or any number) or 1080 wide, and drop the frame rate to 60, 30, 25 or 24 fps. Never larger, and never a higher frame rate than the video has. A lower rate drops frames (60 to 30 keeps every other one); it does not blend them.
- Canvas: the photo Add canvas tool for video. Pad the frame out to 1:1, 4:5, 1.91:1, 9:16 or 3:4, with a margin if wanted, filled with a colour or the video itself stretched and blurred, frame by frame. Drag the picture to move it in the frame. The frame stays within the video's own long edge (and under 4K), so a landscape video in a tall frame gets smaller inside it rather than the frame growing.
- Skin: smooth the skin in every frame, with the photo tool's Strength and Texture, for the whole video. The skin model looks at about 7 frames a second (every 4th frame at 30 fps), on the graphics chip where it can, and its mask is steadied from look to look so the skin does not flicker; the frames between reuse it, and the filter still fits it to each frame's own edges; it starts afresh at each cut, since the next piece can show another face. The filter is the photo one, run on the phone's graphics chip (WebGL2) so a whole video takes minutes rather than hours. The sheet shows the paused frame smoothed (hold the half-circle to compare); playing shows the video as it is. There is no brush, since a painted area would not follow a face that moves.
- Sound: keep the sound or remove it.
- The screen stays on while a video exports, so the phone does not lock itself halfway. If it is locked anyway and the export stops, it starts again from the beginning when you come back.
- Export copies the chosen pieces into a new MP4 without decoding them, so it is fast and the picture and sound are exactly as recorded, 10-bit HDR included. Share or download it as with photos.
- Joined videos are copied the same way when they were all recorded with the same settings (same size, frame rate, codec and HDR or not). When they differ, the picture is re-encoded to H.264 at the size and frame rate of the first piece; videos of another shape are scaled to fit inside it with black bars. Re-encoding is slower and loses a little quality, and the phone cannot encode 10-bit HDR, so HDR video becomes SDR. The export sheet says why and waits for a tap on Re-encode before it starts. Sound is copied when every video's sound matches, and re-encoded otherwise (with silence for a video that has none).
- Size, Canvas and Skin always re-encode the picture to H.264, with the same warnings. The sound is still copied when it can be.
- Why the start snaps: a video stores a whole picture only now and then (a keyframe, about once a second on a Pixel), and the frames in between only as changes from it. A copied clip has to begin on a keyframe, so the start moves back to the keyframe at or before the point you pick, and the Trim sheet says when it has. The end can be any frame.
- Video check: a button on the start screen (and Check in the video tools) lists what this phone's Chrome can encode and decode (H.264 at 1080p and 4K, 30 and 60 fps, HEVC, AAC, Opus), with a short trial run of each encoder, times the skin model on the CPU and on the graphics chip and the skin filter at 1080p and 4K, and copies a plain report.
- File check: a button on the start screen that finds out whether this phone lets retouch save over a photo instead of making a copy. You pick a photo and tap Write back; retouch writes the photo's own bytes back over it, unchanged, reads it again, and copies a plain report. The photo is the same afterwards. Write stripped instead saves the photo over itself the way an export would (encoded again, details removed), so you can see what Google Photos makes of it; Put back restores the original.

## Known limitations

- Video trims and splits start on a keyframe (see above), so a piece can begin before the chosen point: up to about a second on a Pixel clip, more on videos with keyframes further apart. An exact cut avoids that at the cost of a re-encode. Without one, a piece starts in the same place whether the export is copied or re-encoded.
- Right after a cut, the first fraction of a second of sound can click faintly, because sound packets lean on the one before them.
- Video exports are written to the browser's private storage on the phone first (a long 4K clip can be hundreds of MB). The copy is replaced by the next export.
- HDR10 (PQ) videos with separate brightness boxes (mdcv, clli) lose those boxes on export; the colour tags are kept. HLG video, the other HDR kind, does not use them.
- Re-encoding takes time on the phone: 4K runs slower than real time, so a minute of 4K 60 takes two minutes or more.
- Where two pieces meet, the sound can be nudged by up to half a sound packet (about 10 ms) so it never runs backwards.
- A long export that is interrupted by locking the phone starts again from the beginning, so the time spent before the lock is lost.
- Skin smoothing on video runs the filter on every frame and the skin model on about 7 frames a second, so it is the slowest export: run the Video check to see this phone's speed. On the Pixel 9 Pro XL a 10 s clip took about 3 minutes before v0.11.2. A face that moves fast can be a frame or two ahead of its mask. On a phone whose graphics chip cannot run the filter it falls back to JavaScript, which is far slower, and the sheet says so.

- Pixel photos are Ultra HDR JPEGs. Re-encoding drops the HDR gain map, so exports look slightly flatter on HDR screens than the original does.
- Editing happens in the sRGB colour space.
- Background removal is trained on people. Other subjects may not be found at all; the Keep brush can still paint them in. Fine hair against a busy background usually needs some brushing.
- Small people far from the camera (a street scene) cut roughly: feet, hair tops and arms can go soft. The model is made for one person close up; the brush fixes the rest.
- Finding the subject or the skin takes a few seconds on the phone, longest the first time after opening the app, while the model loads.
- The spot eraser is for spots and scratches. It copies texture from nearby, so a very large area can repeat what is beside it, and retouch warns when a stroke is large. Removing whole objects is out of scope.
- Skin smoothing evens out tone and small marks. Larger spots fade but do not vanish; the skin mask can include the eyes and lips, which the filter mostly leaves alone, and the Remove brush can take them out entirely.

## Tests

The app has no build step. The tests need Node.js and Playwright:

```
npm install
npx playwright install chromium
npm test                 # static checks, then behaviour tests in Chromium
bash retouch_mutate.sh   # mutation run over the core image functions
```
