# Kama GRC website

Source for the Kama GRC website: ISO/IEC 27001 readiness and gap mapping for small Indian companies.

Author: Daksh Shah

## What it is

A static site with no build step: plain HTML, CSS and a little inline JavaScript for the animations, the sample Annex A map and the copy-email button. Motion switches off for visitors who ask their device for reduced motion.

- `index.html` – home page with services, how it works, approach to AI and data, sample work, about and contact
- `privacy.html` – privacy note
- `404.html` – not-found page for GitHub Pages
- `styles.css` – all styles, with light and dark themes
- `fonts/` – Archivo variable font, self-hosted, with its SIL Open Font License
- `.nojekyll` – tells GitHub Pages to serve the files as they are

No cookies, analytics, forms or anything loaded from other servers.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

then visit http://localhost:8000.

## Deploy

GitHub Pages: Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.

## Licence

Content and design © 2026 Daksh Shah. All rights reserved.

The Archivo font is © The Archivo Project Authors and is used under the SIL Open Font License 1.1 (see `fonts/OFL-Archivo.txt`).
