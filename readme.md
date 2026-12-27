# Antigravity Cabin Hearth

A cozy, interactive holiday fireplace web app built with plain HTML, CSS, JavaScript, HTML5 Canvas, transparent WebP cutouts, and procedural Web Audio API sound synthesis—no database, sign-in, or external audio files required.

## Features

- **Painterly Cabin Scene:** Full-bleed responsive HTML5 Canvas compositing a stone-and-timber hearth (`cabin_hearth.webp`) with transparent cutouts for the arched firebox and multi-pane winter window, plus separate oak (`log_oak.webp`) and birch (`log_birch.webp`) firewood sprites.
- **Antigravity Dial:** Smoothly transition between gravity presets or dial any custom value from **`-0.5g` to `+1.5g`**:
  - **`1.0g` Classic Fireplace** — Steady downward winter snow and crackling logs nestled on glowing coals.
  - **`0.16g` Lunar Embers** — Slow-motion drifting snow, taller flames, and buoyant log bounces.
  - **`0.0g` Zero-G Ember Orbit** — Floating logs tumbling in a luminous ember orbit with suspended snowflakes and subtle aurora tint.
  - **`-0.3g` Rising Winter Snow** — Inverted buoyancy with logs hovering near the upper arch, sparks rushing skyward, and snow rising outside the window.
- **Interactive Firebox Physics:** Click or tap anywhere inside the firebox to nudge the logs with radial impulse, trigger a woody thud and spark burst, and temporarily boost the flame glow.
- **Procedural Audio (Web Audio API):** Synthesized hearth rumble, gentle air draft, randomized crackles, and wood pops—zero external audio files.
- **Zero-Clutter Controls:** Opens straight into the fireplace with no login or popups. The frosted-glass control dock and title badge auto-hide after inactivity and reappear on mouse movement, touch, or key press.

## Controls & Shortcuts

| Action | Control | Shortcut |
| :--- | :--- | :--- |
| Classic fireplace (`1.0g`) | Mode pill `1.0g` | `1` |
| Lunar embers (`0.16g`) | Mode pill `0.16g` | `2` |
| Zero-G ember orbit (`0.0g`) | Mode pill `0.0g` | `3` |
| Rising winter snow (`-0.3g`) | Mode pill `-0.3g` | `4` |
| Custom gravity (`-0.5g` to `1.5g`) | Antigravity slider | — |
| Nudge logs & burst sparks | Click / tap inside firebox | `Space` |
| Toggle fireplace sound | Sound button / volume slider | `M` |
| Toggle fullscreen | Fullscreen button | `F` |

## Project Structure

```text
.
├── index.html                  # Full-bleed Canvas, physics, Web Audio & UI
├── assets/
│   ├── cabin_hearth.webp       # Transparent stone-and-timber cabin cutout (1344×756)
│   ├── log_oak.webp            # Split oak firewood sprite
│   └── log_birch.webp          # Birch firewood sprite
├── Dockerfile                  # Minimal nginx:1.27-alpine container for Cloud Run
├── nginx.conf.template         # Serves static files on $PORT with asset caching
└── README.md
```

## Run Locally

Because it is plain static HTML/CSS/JS, any local HTTP server works:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

### Run with Docker

```bash
docker build -t antigravity-fireplace .
docker run -p 8080:8080 antigravity-fireplace
```

## Deploy to Google Cloud Run / Antigravity Apps

### Option A: Antigravity Apps (`.cloud.run` domain)

1. Open an **Antigravity Remote Agents** session and connect the **Google Cloud: Antigravity Apps** plugin.
2. Upload or attach this repository (or the bundled archive).
3. Ask Antigravity to deploy the app to your Google Cloud Starter Tier project and map your preferred `.cloud.run` subdomain (for example, `hearth-orbit.cloud.run`, `zero-g-fireplace.cloud.run`, `cabin-embers.cloud.run`, `floating-hearth.cloud.run`, or `lunar-yule-log.cloud.run`).
4. Open the live HTTPS URL, click **Sound** to start the synthesized crackle (browsers require a user gesture before playing audio), and enjoy.

### Option B: Google Cloud CLI (`gcloud`)

```bash
gcloud run deploy antigravity-fireplace \
  --source . \
  --allow-unauthenticated \
  --port 8080
```

## Tech Stack

- Plain **HTML5 / CSS3 / Vanilla JavaScript** (no build step or framework required)
- **HTML5 Canvas 2D** for layered flames, sparks, lighting wash, snow, aurora, and log physics
- **Web Audio API** for procedural fireplace sound synthesis
- **WebP** transparent cutouts and sprites for fast page loads
- **Nginx Alpine** (`Dockerfile`) configured to bind to Cloud Run's `$PORT`
