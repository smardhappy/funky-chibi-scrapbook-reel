# Funky Chibi Scrapbook Reel — Complete Documentation

A practical guide for using, sharing, and preparing assets for the **`funky-chibi-scrapbook-reel`** skill — modeled directly on `This-is-Happy_Mini-Me-Reel_FINAL.mp4`.

---

## 1. What This Skill Creates

A high-retention **`1080 × 1920` (9:16), `30 fps`** personal-brand storytelling reel featuring:

- **Warm tactile notebook paper** (`#FBF3DC`) alternating with muted irony paper (`#EBE1C9`), dark-espresso botanical arch (`#33201A`), dark cinema slate, and a **sage radial sunburst** finale (`#DDE8C2`).
- **Your real white-bordered chibi/bobblehead cutout** animated with playful stop-motion bobbing (`steps(3)`).
- **Oversized funky retro-comic typography**: `Shrikhand` (thick white/ink sticker outline + hard comic drop shadow), `Bricolage Grotesque` (bold setup lines), and `Caveat` (marker annotations).
- **Real proof screenshot cards & phone mockups** (client profiles, views/reach analytics, audience demographics, saved folders, and your own profile with an animated hot-pink ring around the key stat).
- **Dynamic B-roll inserts** — real clips/photos when provided, or built-in animated motion-graphic B-roll widgets (multi-track NLE timeline + sweeping playhead, scrolling phone feed, `● REC` viewfinder card, `Exporting... 99%` progress bar, spinning film reel + letterbox bars, and 7-day smiley streak calendar).
- **Generous top headroom** (`top: 235px`) so headlines never clash with Instagram Reels, TikTok, or YouTube Shorts UI.
- **Interactive end screen (`+2.5–3.0 s` after VO)** with a big centered **`Follow +`** button clicked by an animated cursor (flipping to mint **`✓ Following!`**) and crisp `@handle` pills underneath.
- **Balanced broadcast audio**: **`-14.3 LUFS`** integrated, **`2.8 LU`** LRA, **`-2.8 dBFS`** true peak, cozy `108 BPM` music bed, and synced tactile SFX cues.

---

## 2. Package Contents

```text
funky-chibi-scrapbook-reel/
├── SKILL.md                                    # Agent runbook & Input Gate
├── DOCUMENTATION.md                            # This standalone user guide
├── assets/
│   └── examples/                               # Visual style & character reference images
│       ├── example-chibi-notebook.jpg          # Die-cut chibi sticker on lined notebook paper
│       ├── example-sky-bubble-text.jpg         # White-outlined bubble headline + speech bubbles
│       └── example-torn-paper-collage.jpg      # Torn-paper photo cutout + grid + props
├── references/
│   ├── required-inputs-documentation.md        # Detailed checklist for Character, B-Rolls, Images & Audio
│   └── exact-style-and-motion-spec.md          # Exact hex codes, font sizes, timings & render contract
└── resources/
    └── funky-tokens.css                        # Reusable CSS variables, wallpapers & component classes
```

### Visual Style & Input Examples

| 1. Chibi Sticker on Lined Notebook | 2. Bubble Outline Text + Speech Bubbles | 3. Torn-Paper Collage + Props |
| :---: | :---: | :---: |
| ![Chibi sticker cutout on warm vertical-lined notebook paper](./assets/examples/example-chibi-notebook.jpg) | ![Bobblehead with sticker-outlined bubble headline and speech bubbles](./assets/examples/example-sky-bubble-text.jpg) | ![Torn-paper photo cutout on pastel grid with clapperboard and camera props](./assets/examples/example-torn-paper-collage.jpg) |
| **Main character format** — clean thick white die-cut sticker border, oversized realistic head (`1:3` ratio), illustrated outfit, on `#FBF3DC` lined paper. | **Tutorial / hook lockup** — quiet setup line + bold white-outlined display punch + flanking starburst lines and rounded speech bubbles. | **Collage / creator-role variant** — real-photo body with jagged torn-paper white border, pastel grid wallpaper, angled sticker badge & props. |

---

## 3. Installation & How to Use

| Scope | Where to Copy `funky-chibi-scrapbook-reel/` |
| :--- | :--- |
| **Single video project (recommended)** | `<your-project>\.agents\skills\funky-chibi-scrapbook-reel\` |
| **Global (all projects on this PC)** | `%USERPROFILE%\.gemini\config\skills\funky-chibi-scrapbook-reel\` |
| **Sharing with a teammate / editor** | Send `funky-chibi-scrapbook-reel.zip` (unzip into either folder above) |

Once installed, simply reference the skill name (`funky-chibi-scrapbook-reel`) or paste the request template in **Section 6**.

---

## 4. Assets You Must Provide

Before generating a video, put your files into one clean folder:

```text
reel-inputs/
├── audio/
│   └── voiceover.wav             # Dry narration (required)
├── my character/
│   ├── chibi_standing.png        # White-bordered full-body chibi PNG (required)
│   └── headshot_studio.jpg       # Clean 1:1 studio photo (required)
├── b-rolls/                      # Optional raw clips/photos (else animated B-roll used)
│   ├── recording_selfie.jpg      # BTS take / mirror selfie (.jpg or .mp4)
│   ├── editing_timeline.mp4      # Screen recording of editor timeline (muted)
│   └── scrolling_feed.mp4        # Phone scroll clip (muted)
├── client results/               # 3–6 real screenshots for hook & proof beats
│   ├── profile_1.jpg
│   ├── profile_2.jpg
│   ├── analytics_views.jpg
│   ├── analytics_audience.jpg
│   └── reel_grid_proof.jpg
└── other images/
    ├── own_profile.jpg           # Your own IG/YT profile (irony / 0-posts beat)
    ├── saved_folders.jpg         # Saved collections screenshot
    ├── saved_reels_grid.jpg      # Saved inspiration grid screenshot
    └── reaction_thinking.jpg     # Candid reaction photo sticker
```

### Quick Asset Requirements

| Category | Minimum Needed | Key Quality Rules |
| :--- | :--- | :--- |
| **Character Images** | 1 full-body chibi PNG + 1 studio headshot (1–3 reaction photos recommended) | `>= 1000 px` tall, thick white sticker outline, flat solid `#FBF3DC` cream or `#00FF00` green background, zero harsh shadows |
| **B-Rolls** | 2–5 short clips/photos **or** use built-in animated B-roll widgets | Muted H.264 `.mp4` (`3–6 s`) or sharp `.jpg`, no watermarks |
| **Basic Images & Proof** | 1 own profile shot + 2–4 client profiles + 2–3 analytics + 1–2 saved boards + exact `@handles` | Clear legible numbers; blur/crop anything private before sharing |
| **Voiceover Audio** | 1 clean narration file (`.wav`/`.mp3`/`.m4a`) | Dry close-mic, no baked-in music; `145–155 WPM` storytelling pace works best |

### AI Prompt for Generating a Matching Chibi Character
```text
Create a full-body chibi/bobblehead sticker character of the person in the
attached photo (keep exact face likeness, hairstyle, beard/features, and
expression). Oversized realistic-illustrated head (about 1/3 of total height)
on a cute small hand-illustrated cartoon body wearing [your signature outfit].
Pose: standing straight facing camera, hands in pockets, friendly slight smile.
Add a clean thick white die-cut sticker border around the whole character.
Place on a completely flat uniform warm cream background (#FBF3DC) or solid
bright green (#00FF00) with zero text, zero props, and minimal/no shadow.
```

> Full specs and fallback rules are in [required-inputs-documentation.md](./references/required-inputs-documentation.md).

---

## 5. Production Workflow Summary

1. **Input Gate** — Confirm Character Images, B-Rolls (real or animated fallback), Basic/Proof Screenshots, `@handles`, and Voiceover are staged.
2. **Audio Prep & Transcript** — Normalize VO to `-14.0 to -14.3 LUFS` (`TP <= -1.0 dBTP`), run Whisper word-level transcription (`transcript.json`), and extend the `108 BPM` cozy music bed `+2.5–3.0 s` past VO end with a smooth fade-out.
3. **Cutouts & Cropping** — Flood-fill extract the chibi sticker (keeping white outline intact), make rounded reaction stickers, and crop phone status bars (`top ~4.3%`) from mobile screenshots.
4. **HyperFrames Build (`1080×1920`, `30 fps`)** — Lay out scenes with `top: 235px` headroom, enlarged funky fonts, real proof cards, animated B-roll widgets, 40+ synced SFX cues, and the `Follow + → ✓ Following!` finale.
5. **Visual QA Snapshot** — Inspect rendered PNG frames (headlines, `0 posts` oval alignment, safe zones, card labels, `Follow +` cursor target).
6. **Render & Final Check** — Export with `hyperframes render --quality looks`, then verify duration, codec, loudness (`ebur128`), and decoded frames from the final MP4.

---

## 6. Copy-Paste Prompt Template (For New Episodes)

```text
Use the funky-chibi-scrapbook-reel skill to generate my next video.

- Voiceover: "C:\path\to\voiceover.wav"
- Assets folder: "C:\path\to\reel-inputs"
  (contains: my character/, b-rolls/, client results/, other images/)
- Handles: "@yourbrand" / "@yourfounder"
- Own profile screenshot (for the irony/stats beat): "own_profile.jpg"
- Output file: "Projects\<YYYY-MM-DD_Slug>\05_Exports\02_Master_9x16\<Name>_FINAL.mp4"
- Notes: Keep top headroom >= 235px, big funky typography, real proof cards +
  B-rolls, and end with the interactive Follow + -> Following! button.
```

---

## 7. Quick Visual Style Cheat Sheet

| Element | Setting |
| :--- | :--- |
| Primary Paper / Lines | `#FBF3DC` / `#E6DAC0` (`2 px` vertical lines every `60 px`) |
| Accent Colors | Pink `#FF6FA5` · Butter `#FFE14D` · Mint `#72E09D` · Tangerine `#FF7A2F` · Ink `#2D1418` |
| Setup Font | `Bricolage Grotesque` `800`, `60 px`, `-0.03em` tracking |
| Punch Headline Font | `Shrikhand` `400`, `136 px` (`108 px` md / `88 px` sm), `16 px` outline + `9px 9px 0 #2D1418` |
| Marker Note Font | `Caveat` `700`, `70 px` |
| Top Headline Safe Offset | `top: 235px; left: 42px; right: 42px;` |
| Character Idle Motion | Quantized `steps(3)` bobble (`±2.2°`, `y: -12px`, `0.55 s` yoyo) |

---

## 8. Troubleshooting & Known Pitfalls

- **Black frames during HyperFrames render** → Never exceed ~40 elements using `clip-path`, `radial-gradient`, or `filter: blur`. Keep shadows flat ovals (`rgba(45,20,24,0.16)`) and rotate tape boxes via `transform`.
- **Pink oval drifts off `0 posts` during zoom** → Animate `scale` on the outer `.phone-frame` container (containing both the `<img>` and `<svg>` oval), never on the `<img>` alone.
- **Google Fonts warning (`fonts still loading after 5000 ms`)** → Always check decoded frames of the final MP4 with `ffmpeg` to confirm `Shrikhand`, `Bricolage Grotesque`, and `Caveat` loaded (or self-host their `.woff2` files in `assets/fonts/` for offline reliability).
- **Cursor covers `@handle` pill on the Follow end card** → Aim the cursor tip onto the bottom-right rim of the `Follow +` button above the pills.
- **Music cuts off abruptly on the end card** → Pad `music_bed.wav` with `apad` + `afade=t=out` past `root data-duration`.
- **Chrome fails with exit code `2147483651` in a Windows sandbox** → Run `hyperframes snapshot` / `render` outside the sandbox.
- **No `ffmpeg` audio warning** → Ensure every `<audio>` tag has a unique `id`, no `crossorigin`, and `data-duration <=` its actual WAV length.
