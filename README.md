# Jakub Protasiewicz

Personal landing page for <https://jakubprotasiewicz.com/>. Plain HTML and CSS, with no build step, runtime JavaScript, external fonts or tracking.

## Local preview

Run `python3 -m http.server 8000` from this directory, then open <http://localhost:8000>.

## Hosting

GitHub Pages serves the root of the `main` branch. Keep `CNAME` set to `jakubprotasiewicz.com` and keep `.nojekyll` for direct static publishing. Domain DNS must point to GitHub Pages; DNS and HTTPS status can be checked in the repository's **Settings → Pages**.

## Editing

- `index.html`: semantic page content, SEO and social metadata, and schema.org Person data. Keep metadata consistent when changing the visible content.
- `styles.css`: colours, typography, layout and responsive styles.
- `assets/jakub-protasiewicz.jpg`: locally hosted, 400 × 400 profile photo.
- `assets/favicon.svg` and `assets/favicon.ico`: browser icons.

The hero is contained in `main`; future sections can follow it within `main` after adjusting the hero's grid wrapper as needed.
