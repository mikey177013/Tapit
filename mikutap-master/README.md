# Tapit

An interactive sound & visual playground — click, tap, drag, or press any key to play sounds and trigger colorful shape animations on a deep black canvas.

## Features

- Black-canvas, minimalist aesthetic with clean white typography (Space Grotesk).
- Multiple shapes spawn per tap for a richer, livelier feel.
- Smooth GSAP-powered animations.
- SVG icons (no emoji) for crisp UI on every device.
- Mobile + desktop friendly. Touch and keyboard input supported.

## Run locally

It's a fully static site — just serve the folder:

```bash
cd mikutap-master
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on Vercel

This repo is configured for one-click Vercel deployment via `vercel.json`. Vercel will serve `mikutap-master/` as the static root.

1. Import the repo into Vercel.
2. Vercel auto-detects the static config — no build step required.
3. Deploy.

## Credits

- Created by [mikey177013](https://github.com/mikey177013)
- Built on top of an open-source tap-sound concept inspired by [Patatap](http://patatap.com/).
