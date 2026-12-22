# 🎅 Tobys Santa Run

A single-file, 16-bit retro Christmas arcade sprint game built with vanilla HTML5 Canvas, CSS, and the Web Audio API. Designed for mobile portrait play and desktop browsers with zero external dependencies.

---

## ✨ Features

### 🏃 Gameplay & Physics
- **660m Two-Stage Sprint:**
  - **Level 1 (0m – 330m):** Starry winter night with stacked Christmas presents.
  - **Level 2 (330m – 660m):** Sunset transition with rolling snowballs.
  - **Final Stretch (560m – 660m):** Faster obstacles and a `1.25×` music tempo surge.
- **9 Playable Characters:** Geir, Ole, Stigas, Matias, G.A, Steffen, TBM, Jan E, and Snowman—each with custom 16-bit pixel-art portraits and animated sprites.
- **Stat-Driven Physics:**
  - **Speed:** Raises your top speed cap.
  - **Stamina:** Reduces ground and air drag.
  - **Promille:** Speeds up recovery time after tripping or crashing.
- **Tight Arcade Feel:**
  - **110ms jump buffer** so pressing jump right before landing fires immediately.
  - **Double-jump** flip to clear tall stacked obstacles.
  - **Micro-pattern obstacle spawning** with forgiving circular snowball hitboxes and tight present hitboxes.
  - **Hit-stop freeze & screen-shake** on crashes.
- **Pickups & Hazards:**
  - **☕ Gløgg:** 3-second speed/warmth boost that clears and blocks winter headwinds.
  - **🍬 Candy Cane:** `-0.35s` time bonus.
  - **❄ Headwind Gusts:** Random 2–3 second blizzards that increase drag.

### 🎵 4-Track Procedural Amiga MOD / Chiptune Audio Engine
Built entirely with the Web Audio API (no external MP3s required), featuring a persistent 5-state sound toggle (`♫ 1` → `♫ 2` → `♫ 3` → `♫ 4` → `🔇 OFF`):
1. **Dovregubbens Hall** *(Default)* — Inspired by Edvard Grieg's *In the Hall of the Mountain King* with an 8-bar crescendo.
2. **Settlers Village** — Pastoral medieval flute, lute, and tabor drum.
3. **Santa Jingle Rave** — High-energy 16-bit arcade holiday synth.
4. **Midnight Fjord** — Atmospheric Nordic synthwave.

### 🏆 UI, UX & Technical Polish
- **Local High Score Leaderboard:** Tracks the Top 10 fastest times with Top 3 medals (`🥇 🥈 🥉`), short dates, and a double-tap confirmed `CLEAR` button.
- **Poster / Screenshot Mode:** Clean, shareable leaderboard poster overlay accessible from both the High Score and Result screens.
- **Diegetic Onboarding:** Pulsing `A ↔ B` button cue during the first 55m.
- **Safety & Stability:** Double-tap `← → EXIT?` confirmation during runs, `visibilitychange` auto-pause when switching tabs or locking your phone, HiDPI canvas scaling, and ~20 Hz throttled HUD updates.
- **Installable PWA:** Includes an inline Web App Manifest and SVG app icon for standalone mobile play.

---

## 🎮 Controls

| Action | Mobile Touch | Desktop Keyboard |
| :--- | :--- | :--- |
| **Left Stride (A)** | Tap **A** | `A` or `←` |
| **Right Stride (B)** | Tap **B** | `B`, `D`, or `→` |
| **Jump / Double Jump** | Tap **JUMP** | `Space`, `W`, or `↑` |

> **Tip:** Alternate **A** and **B** to build speed. Pressing the same stride button twice in a row causes a misstep trip!

---

## 🚀 Getting Started

Because the entire game lives in a single HTML file, there is no build step or package installation required.

### Run Locally
1. Clone or download this repository.
2. Open `index.html` in any modern web browser.

### Deploy to GitHub Pages
1. Push `index.html` to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select your main branch and root folder (`/`), then click **Save**.

---

## 🎨 Customization

- **Custom Logo:** Place a `logo.png` file in the same directory as `index.html`. The game automatically detects it and removes solid white backgrounds via a 4-corner flood-fill, falling back to a CSS 16-bit ice title if no image is found.
- **Custom Character Portraits:** You can override any character's pixel-art portrait by adding image URLs or Data URIs to the `CHARACTER_CUSTOM_IMAGES` object inside `index.html`.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).