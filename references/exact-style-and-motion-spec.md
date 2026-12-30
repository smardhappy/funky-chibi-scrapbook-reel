# Exact Style, Typography, Motion, B-Roll & Audio Spec

Verified directly from `Projects/2026-12-30_Mini-Me-Reel/hyperframes-edit/index.html` and the exported `This-is-Happy_Mini-Me-Reel_FINAL.mp4`.

---

## 1. Canvas, Format & Safe Zones

| Spec | Exact Value |
| :--- | :--- |
| Resolution / Aspect | **`1080 × 1920`** (`9:16` Vertical) |
| Frame Rate | **`30 fps`** |
| Video Codec | `H.264 High`, `yuv420p`, `Rec.709` (CRF `16` `--quality looks`) |
| Audio Codec | `AAC`, `48 kHz`, Stereo |
| Top Headline Offset (`.headline-zone`) | **`top: 235px`** (`left: 42px; right: 42px;`) — extra `+80 px` headroom for IG Reels / Shorts UI & Nolan letterbox bar |
| Bottom Margin (Character / Cards) | **`bottom: 215–240px`** (secondary bars); **`bottom: 370px`** (final `Follow +` CTA button) |
| End-Card Hold After VO | **`+2.5 to +3.0 s`** (e.g., `100.24 s` VO → `103.00 s` root duration) |

---

## 2. Exact Color Palette

| Token | Hex | Role |
| :--- | :--- | :--- |
| Notebook Cream | `#FBF3DC` | Primary background paper |
| Vertical Rule Line | `#E6DAC0` | `2 px` vertical lines every `60 px` (`58 px` gap) |
| Dim Paper | `#EBE1C9` | Irony / empty / "Zero posts" scene background |
| Mystery Dark Espresso | `#33201A` | "Remains a mystery" botanical arch outer wall |
| Nolan Cinema Gradient | `#3D2B22 → #221814 → #140D0B` | Dramatic cinema perfectionism scene |
| Sage Sunburst | `#DDE8C2` + `#FBF3DC` | `repeating-conic-gradient` (`12°` wedges at `50% 62%`) for climax & final Follow CTA |
| Comic Ink | `#2D1418` | Primary body ink, card borders, hard offset shadows |
| Soft Ink | `#63443C` | Toast sub-labels, muted empty states |
| Bubblegum Pink | `#FF6FA5` | Primary funky punch headline, pink oval ring, `Follow +` button, starbursts |
| Soft Pink | `#FFA4C6` | Tape boxes, pills, day tiles |
| Electric Butter | `#FFE14D` | Punch text, `★ DAY 1`, `TAKE 17`, `@brandhandle` pills |
| Mint Soda | `#72E09D` | Tape boxes, `✓ Following!` state, botanical arch leaves, export progress bar |
| Tangerine Pop | `#FF7A2F` | `Caveat` handwritten annotations, `"500+"`, `"nothing."` |
| Electric Cobalt | `#2E6BFF` | Optional punch accent & NLE timeline clip |
| Alert Red | `#E53E3E` | `● REC` dot, `APPROVED?` rubber stamp, NLE playhead |
| Instagram Card Dark | `#14171A` | Phone frame bezel / dark UI cards |

---

## 3. Enlarged Funky Typography System

| Class | Font Family & Weight | Size @ `1080×1920` | Outline / Shadow Treatment |
| :--- | :--- | :---: | :--- |
| `.setup-funky` | `Bricolage Grotesque` `800` | **`60 px`** (`lh 1.08`, `-0.03em`) | None on light; `0 6px 0 rgba(0,0,0,0.48)` on dark |
| `.funky-punch` | `Shrikhand` `400` | **`136 px`** (`lh 1.02`) | **`16 px #FFFFFF`** (`paint-order: stroke fill`) + `drop-shadow(9px 9px 0 #2D1418)` |
| `.funky-punch--md` | `Shrikhand` `400` | **`108 px`** | `14 px #FFFFFF` (or `#2D1418` on butter/mint variants) |
| `.funky-punch--sm` | `Shrikhand` `400` | **`88 px`** | `12 px #FFFFFF` (or `#2D1418` on butter/mint variants) |
| `.hand-note` | `Caveat` `700` | **`70 px`** (`lh 1.02`) | Clean marker script (`#FF7A2F`, `#2D1418`, or `#FFE14D`) |
| `.tape-box-text` | `Shrikhand` `400` | **`102 px`** / **`76 px`** (`--sm`) | Inside `8 px #2D1418` rounded pill (`20 px` radius) + `10px 10px 0 #2D1418` shadow |
| `.sticker-pill` | `Bricolage Grotesque` `800` | **`38 px`** | `6 px #2D1418` border + `8px 8px 0 #2D1418` shadow |
| `.msg-body` | `Bricolage Grotesque` `800` | **`36 px`** | Inside white toast (`6 px` border, `8px 8px 0 #2D1418`) |
| `.cta-btn` | `Shrikhand` `400` | **`62–66 px`** | `8 px #2D1418` border + `0 12px 0 #2D1418, 0 0 0 10px #FFFFFF` |

> **Google Fonts CDN**: Load `Bricolage Grotesque`, `Caveat`, and `Shrikhand` via Google Fonts `<link>` (fallbacks: `Fraunces` and `Plus Jakarta Sans` local `.woff2` in `assets/fonts/`). Note: if HyperFrames logs `fonts still loading after 5000 ms` on a slow network, verify decoded MP4 frames via `ffmpeg` to confirm the display faces rendered — or self-host their `.woff2` files inside `assets/fonts/` for 100% offline determinism.

---

## 4. Card Framing, Character Rig & Heavy-Overlay Safety

- **Proof Card (`.proof-card`)**: `8 px #FFFFFF` inner border, `26 px` radius, `box-shadow: 0 0 0 5px #2D1418, 10px 12px 0 #2D1418`. Add a small corner pill (`.proof-tag`) positioned so it never covers key numbers (`top: 10px; left: 10px;` when bottom data matters!).
- **Phone Mockup (`.phone-frame`)**: `480×890 px` (fits cleanly beneath `top: 235px` headline + above Reels UI), `12 px #FFFFFF` border, `48 px` radius, `0 0 0 6px #2D1418, 14px 16px 0 #2D1418`.
- **Chibi Sticker (`.chibi-wrap`)**: `340–420 px` wide, grounded on a **flat oval** `.chibi-shadow` (`rgba(45, 20, 24, 0.16)` — **never** `radial-gradient` or `filter: blur`).
- **Avoid Black-Frame Renders in HyperFrames**: Keep total elements using `clip-path`, `radial-gradient`, or `filter: blur` well under 40 (target **`0`**). Use flat colors, `linear-gradient`, `repeating-conic-gradient`, and `transform: rotate(...)` instead.

---

## 5. Signature Motion, Transitions & B-Roll Specs

| Motion Primitive | Duration / Easing | Details |
| :--- | :--- | :--- |
| Chibi stop-motion bobble | `0.55 s`, `yoyo: true`, `steps(3)` | `rotation: ±2.2°`, `y: -12px` across every scene |
| Headline / card pop-in | `0.22–0.28 s`, `back.out(1.7–1.9)` | `scale: 0.15 → 1.0`, slight tilt settle (`-16° → -8°`, `+14° → +6°`) |
| Pink oval draw-on (`0 posts`) | `0.38 s`, `power2.out` | SVG `ellipse` `stroke-dasharray: 360`, `stroke-dashoffset: 360 → 0`; scale outer `.phone-frame` (`1.0 → 1.04`) so oval stays locked! |
| NLE timeline B-roll playhead | `1.9 s`, `ease: "none"` | Red `6 px` line sweeping `x: 0 → 860px` over 3 colored clip tracks |
| Phone scroll B-roll pan | `2.2–3.1 s`, `power1.inOut` | Tall `height: 112%` `<img>` translates `y: 0 → -95px` inside clipped `.phone-frame` |
| `TAKE` counter tick | Hard text swap + `scale: 1.2` pop | Jumps `TAKE 01 → 07 → 12 → 17` on spoken words with `stamp.wav` |
| Export progress bar | `2.2 s`, `power2.out` | Bar fills `15% → 99%` inside dark `#1B181A` render widget |
| Nolan spinning reel | `6.8 s`, `ease: "none"` | `rotation: 0 → 360°` behind `108 px` top/bottom black cinema bars |
| 7-day smiley streak parade | `0.18 s`, `stagger: 0.12 s`, `back.out(2.0)` | 7 rounded tiles (`M T W T F S S`) pop left-to-right at bottom |
| `Follow + → ✓ Following!` click | `0.72 s` glide + `0.08 s` press + `0.12 s` flip | Cursor stops on bottom-right rim of button (never over `@handle` pills!), clicks (`click.wav` + `chime.wav`), button flips pink → mint |

---

## 6. Audio Mixing & Mastering Benchmarks

- **Target Master**: **`-14.3 LUFS` integrated** · **`2.8 LU` LRA** · **`-2.8 dBFS` true peak** (verified on `This-is-Happy_Mini-Me-Reel_FINAL.mp4`).
- **Levels inside HyperFrames**:
  - `vo-main`: `data-volume="1.0"` (normalized to `-14 LUFS` prior to import).
  - `bgm-bed`: `data-volume="0.18"` (`108 BPM` cozy pluck/kalimba bed, faded gently over the final `2.4 s`).
  - Tactile SFX track: `data-volume="0.22–0.44"`, placed **1–2 frames (`0.03–0.06 s`) before** the visual apex.
- **Unique `<audio id>` Rule**: Every `<audio>` tag MUST have a unique `id`, matching `data-duration <=` actual WAV length (no truncation warnings), and NO `crossorigin`.
