# Cabin Hearth

An interactive, browser-based virtual fireplace designed to bring the atmosphere of a warm cabin to your screen. Explore a living hearth, experiment with unusual gravity settings, and interact with the firewood, sparks, and ambient sound.

## Overview

**Cabin Hearth** is a lightweight visual experience built with vanilla HTML, CSS, and JavaScript. The fireplace scene is rendered on an HTML Canvas, with a small control dock for adjusting the simulation and sound.

The experience includes four gravity presets — from a traditional fireplace to floating embers and rising winter effects — alongside a custom gravity control for experimenting between them.

## Features

- **Animated fireplace:** Canvas-based fire, glowing embers, sparks, and warm ambient lighting.
- **Gravity presets:** Switch between Classic, Lunar, Zero-G, and Rising modes.
- **Custom gravity control:** Adjust gravity from **-0.5g to 1.5g** using the antigravity dial.
- **Interactive firewood:** Click or tap the firebox to nudge the logs and release a burst of sparks.
- **Ambient audio:** Procedurally generated fireplace ambience and crackling sounds, with an on/off toggle and volume control.
- **Fullscreen mode:** Expand the experience for an immersive display.
- **Responsive interface:** Controls adapt to smaller screens and automatically fade out when idle.

## Gravity Modes

| Mode | Gravity | Behaviour |
|---|---:|---|
| Classic Fireplace | `1.0g` | Traditional gravity-driven firewood and embers. |
| Lunar Embers | `0.16g` | Reduced gravity creates slower, lighter movement. |
| Zero-G Ember Orbit | `0.0g` | Firewood and embers drift in a floating, orbital-style scene. |
| Rising Winter Snow | `-0.3g` | Inverted gravity creates an upward-moving effect. |

Use the antigravity dial to explore custom values between `-0.5g` and `1.5g`.

## Controls

### Mouse and touch

| Action | Interaction |
|---|---|
| Change gravity | Select a preset or drag the antigravity dial. |
| Nudge the fire | Click or tap inside the fireplace. |
| Toggle sound | Use the **Sound** control. |
| Adjust volume | Move the volume slider. |
| Toggle fullscreen | Use the fullscreen control. |

### Keyboard shortcuts

| Key | Action |
|---|---|
| `1` | Classic Fireplace (`1.0g`) |
| `2` | Lunar Embers (`0.16g`) |
| `3` | Zero-G Ember Orbit (`0.0g`) |
| `4` | Rising Winter Snow (`-0.3g`) |
| `Space` | Nudge the firewood and create sparks |
| `M` | Toggle audio |
| `F` | Toggle fullscreen |

## Getting Started

The project is a static website. It does not require a package manager, build step, or framework installation.

### 1. Clone the repository

```bash
git clone https://github.com/Goutham990/Cabin-Hearth.git
cd Cabin-Hearth
```

### 2. Run locally

You can open `index.html` directly in a modern browser. Alternatively, start a local development server with Python:

```bash
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

## Tech Stack

- **HTML5** — page structure and Canvas element
- **CSS3** — layout, responsive styling, and interface transitions
- **Vanilla JavaScript** — animation loop, interactions, and simulation logic
- **Canvas 2D API** — fireplace visuals, particles, glow, and animation
- **Web Audio API** — generated ambient and interaction sounds
- **Fullscreen API** — immersive display mode

The interface loads the **Inter** and **Playfair Display** typefaces from Google Fonts, with system-font fallbacks.

## Project Structure

```text
Cabin-Hearth/
├── index.html    # Application markup, styles, and JavaScript
└── README.md     # Project documentation
```

## Browser Support

Use a recent version of Chrome, Firefox, Edge, or Safari for the best experience. JavaScript, Canvas 2D, and pointer events must be enabled. Audio playback may require an initial user interaction because of browser autoplay policies.

## Deployment

Because this is a static website, it can be hosted on any static web hosting service. To publish it with GitHub Pages:

1. Open the repository's **Settings**.
2. Navigate to **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then save.

Once GitHub Pages finishes publishing, the site URL will be shown in the Pages settings.

## License

No license is currently specified in this repository. Add a `LICENSE` file before distributing or reusing the project under specific usage terms.

---

Created by [Goutham Karamtoth](https://github.com/Goutham990).
