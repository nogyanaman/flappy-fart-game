# Flappy Fart

A flappy-bird style browser based game built as a first-time game development experiment.  
Inspired by the viral "Tiger Shroff fart" internet moment — a clip from *Baaghi* promotions where Tiger Shroff sat on a horn during a game segment, producing a sound widely misreported as flatulence. He later clarified on Instagram Live with Kriti Sanon that it was the horn, not a fart.

## Overview

**Flappy Fart** is a single-file HTML5 arcade game packaged as desktop and mobile applications. The project was developed to explore the feasibility of building and shipping a game using AI-assisted development, without prior experience in heavyweight and complex game engines such as Unity or Godot.

### Technical Stack

| Layer | Technology |
|-------|-----------|
| Core | HTML5 Canvas + Vanilla JavaScript |
| Desktop Runtime | Electron (v33.4.11) — portable `.exe` |
| Mobile Runtime | Android WebView — `.apk` |
| Assets | Base64-encoded image sprites embedded in HTML |
| Build Tooling | electron-builder (Windows), aapt2 + apksigner (Android) |

### Features

- Single-screen flappy-style gameplay with procedural obstacle spawning
- Touch and pointer input (mobile-friendly, thumb-zone HUD on phones)
- Persistent high score via `localStorage`
- Mute toggle for audio
- Fullscreen support
- Responsive canvas scaling with device pixel ratio handling
- Optimized asset loading with fallback timeouts for WebView compatibility

## Controls

| Platform | Input |
|----------|-------|
| PC | `Space`, `Up Arrow`, `W`, or mouse click |
| Android | Tap anywhere on the screen |
| Pause | `P` or `Escape` |
| Mute | `M` |
| Fullscreen | `F` |

## Distribution

Because the Windows `.exe` exceeds GitHub's 25 MB file upload limit, builds are hosted on Google Drive:

- **Windows (Portable `.exe`)**: [Download](https://drive.google.com/file/d/1Kj6lXhbDHFm8V1dl77HLM-pIJxlTk5z7/view?usp=drivesdk)
- **Android (`.apk`)**: [Download](https://drive.google.com/file/d/1lRk1mYUtZFb8YaNY4_PorZDKfQjQIh3O/view?usp=drivesdk)

## Source

- `index.html` — Complete game source (HTML, CSS, JavaScript, embedded assets)
- `package.json` — Electron build configuration

## Notes

This is a hobby project created for entertainment and learning. No commercial intent. The meme reference is used in good humor only not to mock anyone.

## License

Unlicensed — free to use, modify, and distribute.
