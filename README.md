# RAHBAR FLY OVERSEAS — Vertical Marketing Promo (9:16)

An automated, code-driven **9:16 vertical promotional video** created for **RAHBAR FLY OVERSEAS**, a government-approved overseas recruitment and travel agency. Built with **HyperFrames**, **HTML5/CSS3**, **GSAP**, and multi-track audio mixing, the video highlights the agency's core services, zero-advance-payment policy, and contact channels in Bengali.

---

## Final Video Preview

<p align="center">
  <img src="preview.png" alt="RAHBAR FLY OVERSEAS Final Video Screenshot" width="360" />
</p>

- **Final Rendered Output:** [`rahbar_fly.mp4`](./rahbar_fly.mp4)

---

## Video Specifications

| Property | Value |
| :--- | :--- |
| **Resolution** | `1080 × 1920` (9:16 Vertical — Reels / Shorts / TikTok) |
| **Frame Rate** | `30 fps` |
| **Duration** | `33.60 seconds` |
| **Video Codec** | `H.264` |
| **Audio Codec** | `AAC` |
| **Bitrate** | `~5.04 Mbps` |
| **File Size** | `~20.2 MB` (`21,160,791 bytes`) |

---

## Technologies & Stack Used

### 1. Video Composition & Motion Engine
- **[HyperFrames](https://github.com/hyperframes)** — HTML-to-video composition engine used to structure the deterministic timeline (`data-start`, `data-duration`, `data-track-index`, `data-track-kind`), modular sub-compositions (`data-composition-src`), and configurable theme/brand variables (`data-composition-variables`).
- **HTML5 & CSS3** — Fixed `1080×1920` canvas layout with layered graphics and caption tracks.
- **GSAP 3.12.5 (`gsap.min.js`)** — Keyframe and timeline-driven UI animations, transitions, and motion graphics across scenes.

### 2. Typography & Localization
- **Hind Siliguri** (`HindSiliguri-Medium.ttf`, `HindSiliguri-Bold.ttf`) — Primary Bengali & Latin display font loaded via `@font-face`.
- **Nirmala UI** (`Nirmala.ttc`) — Fallback system font support for Bengali script rendering.

### 3. Multi-Track Audio Architecture
All audio tracks are synchronized directly in `index.html`:
- **Track 3 — Voiceover (`assets/audio/voiceover.mp3`)**: Full Bengali narration (`0.00s – 33.58s`, volume `1.0`).
- **Track 4 — Background Music (`assets/audio/bgm_corporate.mp3`)**: Uplifting corporate BGM (`0.00s – 33.58s`, ducked to `0.20` volume with `0.4s` fade-in and `1.0s` fade-out).
- **Track 5 — Transition SFX (`assets/audio/sfx_whoosh.wav`)**: Whoosh sound effects placed at key scene and beat transitions (`7.88s`, `15.36s`, `18.60s`, `22.47s`, `28.15s`).
- **Track 6 — Accent SFX (`assets/audio/sfx_payment_success.wav`)**: Payment success chime cues (`4.20s`, `25.23s`) reinforcing the zero-advance-payment message.

### 4. Media Processing & Encoding
- **FFmpeg (`v9.1`)** — Used for final video/audio encoding, stream inspection (`ffprobe`), and preview frame extraction (`preview.png`).

---

## Scene & Timeline Breakdown

| Track / Scene | File | Start | Duration | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Scene 1** | [`compositions/scene1.html`](./compositions/scene1.html) | `0.00s` | `7.94s` | Hook & brand introduction |
| **Scene 2** | [`compositions/scene2.html`](./compositions/scene2.html) | `7.94s` | `7.48s` | Work permit & country highlights |
| **Scene 3** | [`compositions/scene3.html`](./compositions/scene3.html) | `15.42s` | `7.11s` | Travel, ticketing & document services |
| **Scene 4** | [`compositions/scene4.html`](./compositions/scene4.html) | `22.53s` | `5.68s` | Zero advance payment & trust guarantee |
| **Scene 5** | [`compositions/scene5.html`](./compositions/scene5.html) | `28.21s` | `5.37s` | Call to action & contact details |
| **Captions** | [`compositions/captions.html`](./compositions/captions.html) | `0.00s` | `33.58s` | Synchronized Bengali captions overlay |

---

## Project Structure

```text
RAHBAR FLY OVERSEAS/
├── index.html                  # Main HyperFrames root composition & audio timeline
├── preview.png                 # Screenshot captured from the final rendered video
├── rahbar_fly.mp4              # Final rendered 1080x1920 H.264/AAC promo video
├── content.txt                 # Source Bengali script, services & contact details
├── logo.jpg                    # Brand logo
├── RoBiN.png                   # Thumbnail / graphic asset
├── compositions/               # Modular HTML/GSAP scene & caption compositions
│   ├── scene1.html
│   ├── scene2.html
│   ├── scene3.html
│   ├── scene4.html
│   ├── scene5.html
│   └── captions.html
├── assets/                     # Production fonts, images, and multi-track audio
│   ├── audio/
│   ├── fonts/
│   └── images/
└── assests/                    # Additional source imagery & country visuals
```

---

## Preview & Render

To preview or re-render the video locally with the HyperFrames CLI:

```bash
# Preview the composition in the browser
npx hyperframes preview

# Render the final MP4 output
npx hyperframes render
```

---

## Featured Agency Details

- **Agency:** RAHBAR FLY OVERSEAS (Government-Approved Agency)
- **Services:** Work Permit Visas (Saudi Arabia, Dubai, Qatar, Kuwait, Maldives, Mongolia, Europe), Visit Visas, International Air Tickets, Hajj & Umrah Visas, Medical, Passport, Birth Registration & NID Services
- **IMO / WhatsApp:** `+8801901-404200`, `+8801901404201-5`
- **Facebook Page:** [RAHBAR FLY OVERSEAS](https://www.facebook.com/share/18zQMkcNsK/)
- **Facebook Group:** [Join Group](https://www.facebook.com/share/g/1djqCAw1nR/)
- **YouTube:** [@RAHBARFLYOVERSEAS5262](https://www.youtube.com/@RAHBARFLYOVERSEAS5262)
