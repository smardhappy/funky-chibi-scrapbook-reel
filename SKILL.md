---
name: funky-chibi-scrapbook-reel
description: >-
  Builds high-retention 9:16 "Funky Chibi Scrapbook" personal-brand storytelling
  reels modeled exactly on This-is-Happy_Mini-Me-Reel_FINAL.mp4 (warm lined
  notebook paper, white-bordered chibi cutout bobblehead, oversized funky
  Shrikhand/Bricolage Grotesque/Caveat sticker typography, hard comic offset
  shadows, real proof screenshot cards, animated B-roll inserts, generous top
  headroom, and an interactive Follow + → ✓ Following! end screen). Use this
  skill whenever the user asks to create or edit a reel in this exact funky
  chibi scrapbook style, asks what assets to provide for a new episode, or
  hands over a voiceover with character images, b-rolls, and basic proof images.
---

# Funky Chibi Scrapbook Reel Skill

Replicate the exact look, layout, enlarged funky typography, bobblehead motion, real proof-card framing, animated B-roll inserts, `-14.3 LUFS` audio mix, and interactive `Follow + → ✓ Following!` finale built in `Projects/2026-12-30_Mini-Me-Reel/`.

## Reference Map

- **Required inputs & creator handoff guide** (character images, B-rolls, basic images, voiceover, folder layout, AI prompts, missing-asset fallbacks): [required-inputs-documentation.md](./references/required-inputs-documentation.md)
- **Exact visual, typography, motion, B-roll & audio spec** (`1080×1920`, hex palette, sizes, safe zones, scene timings, SFX map, HyperFrames rules): [exact-style-and-motion-spec.md](./references/exact-style-and-motion-spec.md)
- **Ready-to-use CSS tokens & component classes**: [funky-tokens.css](./resources/funky-tokens.css)
- **Visual style & character examples**: `assets/examples/` (`example-chibi-notebook.jpg`, `example-sky-bubble-text.jpg`, `example-torn-paper-collage.jpg`)

---

## Step 0 — Input Gate (Check Before Editing)

Before writing a single line of HTML, verify the user provided the 4 input groups documented in [required-inputs-documentation.md](./references/required-inputs-documentation.md):

1. **Character Images** — Minimum 1 clean white-bordered **chibi/bobblehead portrait** (preferred: uniform cream or chroma-green BG) **plus** 1–2 real reaction photos (e.g., studio headshot + thinking/smirk photo).
2. **B-Rolls** — Either 2–5 short **real video clips / screen recordings / behind-the-scenes photos** (e.g., mirror selfie recording, editing timeline, filming, client chat) **or** confirm fallback to the built-in animated motion-graphic B-roll widgets (NLE timeline + playhead, scrolling phone pan, `Exporting... 99%` bar, spinning film reel, 7-day smiley streak parade).
3. **Basic Images & Proof Screenshots** — Creator's real **Instagram/channel profile screenshot** (for the irony/zero-posts beat), **3–6 client result / analytics screenshots** (views, growth, audience demographics), **1–2 saved folder / inspiration board screenshots**, plus exact **`@handles`** (brand + founder) for the end screen.
4. **Voiceover Audio** — Spoken narration (`.wav`/`.mp3`/`.m4a`, dry close-mic). Confirm any extra end-hold duration (default `+2.5–3.0 s` after VO ends for the interactive `Follow +` end card).

> If any asset is missing, ask concisely for the missing group OR list the exact fallback you will use (see Section 5 of [required-inputs-documentation.md](./references/required-inputs-documentation.md)). Never invent fake client analytics or placeholder handles unless explicitly told to use mockups.

---

## Step 1 — Prep Audio & Word-Level Transcript

1. Probe duration & loudness of the voiceover (`ffprobe` + `ffmpeg ebur128`).
2. Normalize voiceover to **`-14.0` to `-14.3 LUFS` integrated**, `LRA ≈ 2.8–4.0 LU`, `TP <= -1.0 dBTP`, stereo `44.1/48 kHz`:
   ```powershell
   ffmpeg -y -i voiceover.wav -af "loudnorm=I=-14:TP=-1.0:LRA=4:linear=true" -ar 44100 -ac 2 assets/voiceover.wav
   ```
3. Transcribe with word-level timestamps (`whisper` `large-v3-turbo` → `transcript.json`) so every headline pop, card reveal, pink oval draw-on, and scene cut lands on the exact spoken word.
4. Prepare a cozy **`108 BPM` pluck/kalimba music bed** padded `+2.5–3.0 s` past the voiceover end with a smooth `2.4 s` fade-out (`volume: 0.18`), plus tactile SFX (`pop.wav`, `pop_hi.wav`, `marker.wav`, `paper_flip.wav`, `stamp.wav`, `click.wav`, `chime.wav`, `whoosh.wav`).

---

## Step 2 — Extract Transparent Cutouts & Crop Proof Cards

1. **Chibi character cutout (`happy_chibi_full.png`)**:
   - Flood-fill from all 4 borders on uniform background pixels (cream paper: `(R - B) >= 9 & R > 195 & G > 185 & B > 155`; dark navy portrait: `(B - R) > 24 & (B - G) > 10 & R < 40 & B < 105`; green screen: green chroma excess).
   - Keep the **white die-cut sticker outline** intact; fill interior holes; keep the largest connected foreground component; apply `0.7 px` edge feather; scale to `1200 px` tall RGBA PNG.
   - **Visually inspect** the extracted PNG via `read_file` to verify zero eaten hair/shoes and zero stray background shadows!
2. **Real portrait / reaction stickers**: Crop tightly, round corners (`48 px` radius) or chroma-key, and add a smooth `12 px` white die-cut sticker border.
3. **Proof / profile / saved screenshots**: Crop Android/iOS status bars (`top: ~4.3%`) and dead bottom black bars (`bottom: ~4–12%`) so only crisp content fills the card. Resize max width `900–1080 px`.

---

## Step 3 — Build the HyperFrames Composition (`1080×1920`, `30 fps`)

Apply [funky-tokens.css](./resources/funky-tokens.css) and every rule in [exact-style-and-motion-spec.md](./references/exact-style-and-motion-spec.md):

1. **Canvas & Headroom**: Root `1080×1920`, `30 fps`, `data-duration = VO_duration + ~2.8 s`. Set **`.headline-zone { top: 235px; left: 42px; right: 42px; }`** for generous Instagram Reels/Shorts top safe-zone headroom. Keep bottom elements clear of Reels UI (`bottom >= 215 px` for secondary bars; `350+ px` for primary CTA).
2. **Enlarged Funky Typography**:
   - **Setup lines**: `Bricolage Grotesque` `800`, `60 px`, `-0.03em` tracking (`#2D1418` on light / `#FFF6E0` on dark).
   - **Punch headlines**: `Shrikhand` `400`, `136 px` (`108 px` `--md`, `88 px` `--sm`), thick white (`16 px`) or dark-ink sticker outline (`-webkit-text-stroke` + `paint-order: stroke fill`), hard comic drop shadow `9px 9px 0 #2D1418`.
   - **Annotations**: `Caveat` `700`, `70 px`, tangerine (`#FF7A2F`) or dark ink (`#2D1418`).
   - **Chunky tape pills**: `tape-box` with `8 px` `#2D1418` border, `10px 10px 0 #2D1418` shadow, `102 px` / `76 px` `Shrikhand` text.
3. **Wallpaper Alternation (Prevent Fatigue)**:
   - Primary: Cream vertical-lined notebook paper (`#FBF3DC`, lines `#E6DAC0`).
   - Irony / empty beat: Muted dim paper (`#EBE1C9`).
   - "Mystery / behind the scenes" beat: Dark espresso (`#33201A`) with cream botanical arch.
   - Cinema / perfectionism beat: Dark slate gradient (`#3D2B22 → #140D0B`) + `108 px` black letterbox bars.
   - Climax & final `Follow` end screen: Sage radial sunburst (`#DDE8C2` / `#FBF3DC`).
4. **Heavy-Overlay Safety**: **Never** use `clip-path`, `radial-gradient`, or `filter: blur()` across dozens of nodes (HyperFrames warns at ~40 heavy overlays, which can cause black-frame captures). Use flat semi-transparent ovals for contact shadows, solid linear/conic wallpapers, and `transform: rotate(...)` instead of `clip-path`.
5. **Chibi Puppet Motion**: Quantized stop-motion bobble (`rotation: ±2.2°`, `y: -12px`, `duration: 0.55s`, `yoyo: true`, `ease: "steps(3)"`) on every `.bobble-chibi`. Never leave the character static!
6. **Proof Cards & Animated B-Roll**:
   - Wrap real screenshots in `.proof-card` (thick `#FFFFFF` frame + `5px` `#2D1418` outer ring + `10px 12px 0 #2D1418` comic shadow) or `.phone-frame` (`48 px` radius).
   - For the profile irony beat, animate a hot-pink SVG oval (`#FF6FA5`, `stroke-dashoffset: 360 → 0`, `0.38 s`) around the exact post count **and** scale the outer `.phone-frame` (not the `<img>` alone) so the ring stays locked.
   - Layer B-roll inserts: real B-roll clips/photos when supplied, plus animated NLE timeline strip (`#2E6BFF`/`#FF6FA5`/`#72E09D`/`#FFE14D` + sweeping red playhead), vertical scrolling phone pan, `● REC` monitor insert, `Exporting... 99%` bar, spinning film reel, and 7-day smiley streak calendar parade (`M T W T F S S`).
7. **Dedicated Interactive `Follow` End Card (`+3.0–3.5 s` final scene)**:
   - Sage sunburst BG + `"follow so he / can't back out!"` + chibi character + **big centered pink `Follow +` button** (`width: 560 px`, `66 px` `Shrikhand`) + **real `@handle` pills** below.
   - Animated cursor glides onto the button rim (never covering the handle pills!), clicks (`scale: 0.92`, `click.wav` + `chime.wav`), and swaps cleanly to mint **`✓ Following!`**.
8. **SFX Placement**: Place one `<audio>` cue (unique `id`, no `crossorigin`) **1–2 frames before** each card pop, tape wipe, scene swap, stamp, click, and payoff chime.

---

## Step 4 — Visual QA Before Rendering

Run `hyperframes.cmd snapshot --at <key_timestamps>` (outside Windows sandbox if Chrome exits with `2147483651`) and inspect the PNGs via `read_file`:
- [ ] All 3 Google Fonts loaded (`Shrikhand`, `Bricolage Grotesque`, `Caveat`).
- [ ] Top headroom is generous (`>= 220 px` above headlines; nothing hits the Nolan top black bar).
- [ ] Chibi cutout has clean hair/edges and grounded shadow across both light and dark wallpapers.
- [ ] Pink oval on the profile screenshot sits **dead-center** on the post count (e.g., `0 posts`).
- [ ] Every card badge / pill is readable (no overlapping tags hiding important numbers like `99%` or `@handles`).
- [ ] Final cursor lands **on the `Follow +` button**, leaving `@handle` pills 100% uncovered.

---

## Step 5 — Render & Final Output Verification

1. Render master:
   ```powershell
   hyperframes.cmd render --quality looks -o "05_Exports/02_Master_9x16/<Title>_FINAL.mp4"
   ```
2. Verify via `ffprobe` (`1080×1920`, `30 fps`, exact `duration`, `H.264 yuv420p`, `AAC 48 kHz stereo`) and `ebur128` (`-14.0` to `-14.5 LUFS`, `LRA 2.5–4.0 LU`, `TP <= -1.0 dBTP`).
3. Extract decoded frames from the final MP4 (especially the profile oval frame and the clicked `✓ Following!` frame) and visually inspect before delivering.
