# Isa Lie — portfolio v2

Open `palette-preview.html` to compare five palettes; the published default remains Forest & Oat. Change `defaultTheme` in `theme.js` to select a different default. The preview page is optional for publication.

## Run locally
Run `python -m http.server 8000` in this folder, then visit http://localhost:8000. No build step. The carousel requires an internet connection to a pinned Three.js r95 CDN and WebGL.

## Publish
Back up the original repo (branch), copy this folder's contents into the existing root, merge images, commit and push. No direct changes have been made to GitHub.

## Changes
- Restored homepage looping muted Vulkan video (MP4 plus WebM fallback, pause control, reduced-motion handling).
- Restored original carousel project JavaScript in `carousel.js`, new styled `Course307.html`, homepage and work page links. Original partner-project attribution retained. Replaced obsolete course-specific variable-radius geometry helper with a local compatibility implementation and remote background textures with generated wood/star textures. Kept original models, animation and camera logic; added buttons, touch drag and responsive rendering. External Three.js dependency and WebGL execution require verification in an internet-connected browser.
- The original code identifies the author as Isa Lie; no unconfirmed legal name has been added.
- Private employer details are intentionally omitted; confirm public wording and assets before deployment. Retain original repository license and template files for legacy content.
