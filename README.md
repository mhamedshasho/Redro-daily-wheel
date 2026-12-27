# Redro Daily Wheel

A lightweight Arabic daily decision wheel. No build step or package installation is required.

## Run locally
Open `index.html` in a modern browser.

## Publish with GitHub Pages
1. Open the repository **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. Push to `main` (or run the **Deploy Redro Daily Wheel** workflow manually from Actions).

The workflow publishes the root folder automatically.

## Features
- Responsive Arabic RTL interface with Cairo typography.
- Editable wheel entries (2–12 items).
- Smooth wheel animation and selected-result announcement.
- Confetti celebration when the wheel stops.
- Optional sound toggle.
- Reduced-motion preference support.

## External libraries and assets
- [Howler.js 2.2.4](https://howlerjs.com/) for audio playback.
- [canvas-confetti 1.9.3](https://github.com/catdad/canvas-confetti) for the celebration animation.
- [Mixkit sound effects](https://mixkit.co/free-sound-effects/win/) for the click and winning chime. Review the [Mixkit Sound Effects Free License](https://mixkit.co/license/modal/sfxFree/) for usage terms.

The wheel remains usable if an optional sound or animation library fails to load. Audio starts only after user interaction and can be muted at any time.
