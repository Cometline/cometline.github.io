# cometline.github.io

Static marketing site for Cometline, intended for GitHub Pages.

## Files

- `index.html` — landing page markup
- `styles.css` — site styling
- `static/` — Orb, Minako, and Souma face renders, app icons, the original `intro.mp4` below the hero, UI screenshots, and cobalt editorial backgrounds. Landscape frames (`visual-nebula.webp`, `visual-constellation.webp`, `visual-comet.webp`) are for desktop. Matching 9:16 portraits (`*-portrait.webp`) are used below 1080px.

## Updating the hero

Copy the three transparent `static/*-face.png` files from the Cometline product repo. They are static renders of the built-in faces in Storybook’s **Personas → FaceAvatar → Sheet**. The header uses the product’s `cometline/static/app_icon.png` resized to 96 px. The favicon is a 64 px Orb without the tile. Keep the orbit animation behind `prefers-reduced-motion: no-preference`.

Preview with `python3 -m http.server 8000` and check `/` and `/privacy/` at desktop and phone widths.

## Publishing on GitHub Pages

Use GitHub Pages with deployment from the repository root on the default branch.
