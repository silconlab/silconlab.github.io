# SILCON (주식회사 실컨) Official Website — v26

GitHub Pages deployable multi-file build packaged from the approved v26/v27 UX preview.

## Structure
- `index.html` — Main landing page (SEO meta, Open Graph, JSON-LD, official inline vector logo, `#privacyModal`, unified consultation form)
- `css/style.css` — Minified single-block stylesheet with responsive layout, neutral card defaults, hover/focus highlight states, custom visible privacy checkbox, and dropdown highlight pulse
- `js/main.js` — Hero slider, mobile nav, case filter, per-field blur/input + full 6-field submit validation, dropdown pulse, privacy modal, and Google Sheet Web App submission
- `.github/workflows/deploy.yml` — GitHub Pages deployment workflow (carried over from v25)
- `.gitignore` — Repository ignore rules (carried over from v25)

## Pre-Deploy Note
- Replace placeholder `https://silconlab.com/assets/og-silcon.png` in `index.html` once the final OG image is hosted.
