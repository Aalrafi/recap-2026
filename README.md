# 2026 Recap — Polaroid Template Maker (v1.1)

One self-contained `index.html`. No server, no sign-up, no external fonts/CDNs/images.
Photos and videos are read in the browser only and never uploaded.

## What it makes

- **Reel 9:16 (1080×1920)** — finished video, no other app needed.
- **Post 4:5 (1080×1350)** — same designs in post size.
- **Green Screen 9:16** — polaroid stack only on bright green, for chroma key
  in VN or Edits over any background (the Snapfall-style workflow, built in).

Designs: **Day Stack** (snow mountains, "year in moving frames"),
**Night Fan** (dusk arc fan, "Year went in a blink"),
**Snow Goodbye** (snowy trees, "Goodbye 2026").
All have the left title, right phrase, bottom line, and a handwritten date on each polaroid.
Backgrounds are drawn in code (original, not copied photos); you can also use your own background photo.

## How to use (3 steps on the page)

1. **Add your photos** — tap the big dashed area (or drag files onto it). Up to 30;
   10–20 look best. Short videos play muted inside the polaroid. Edit each date,
   reorder with ↑ ↓, or Sort by date. Demo cards play until you add your own.
2. **Pick a template (3 styles on the first screen) + size** — Day / Night / Snow cards, plus Reel / Post / Green Screen size.
3. **Download your video** — one big button showing format and estimated size.
   Keep the page open while it records, then tap the green save button.
   A PNG poster of the current frame can be saved too.

Words, seconds per photo, swing and background photo live under **More options**.

## Quality settings (exact)

- Canvas exactly 1080×1920 (Reel/Green) or 1080×1350 (Post); `captureStream(30)`.
- `MediaRecorder` with explicit `videoBitsPerSecond` (the browser default ~2.5 Mbps
  would pixelate): **14,000,000** for Reel/Green, **12,000,000** for Post.
- MIME preference: `video/mp4;codecs=avc1.640028` → `video/mp4;codecs=avc1` →
  `video/mp4` → WebM VP9/VP8 fallback (page warns WebM may need converting for
  Instagram and suggests Chrome). Actual `recorder.mimeType`, bitrate and estimated
  size are shown before export; actual file size after.
- `recorder.start()` with no timeslice (MP4 duration correctness); progress from the page timer.
- Photos decoded at full original size (`createImageBitmap` / `decode()`),
  drawn with `imageSmoothingQuality="high"` and cover-crop from original pixels —
  never from the small list thumbnail. PNG poster is lossless at full canvas size.
- Animation is timestamp-driven (`requestAnimationFrame`), backgrounds pre-rendered,
  so dropped frames don't change timing.

Instagram always re-encodes uploads — there is no lossless upload. This exports at
high quality so the post stays as clear as possible, and the page includes tips:
use originals (not WhatsApp/Messenger copies), turn on Instagram
Profile > Menu > Media quality > Upload at highest quality, post on good Wi-Fi,
and post the downloaded file itself (no screen-recording).

## Caveats

- Export is real-time: a 8-second recap takes ~8 seconds to record, tab open.
- Browsers without `MediaRecorder` can still preview and save a PNG poster.

## Privacy

Everything runs locally in the tab. Closing the tab discards your photos from the page.
Nothing is sent anywhere; there is no account and no tracking.
