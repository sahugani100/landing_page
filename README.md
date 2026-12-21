# Jakub Protasiewicz

Personal landing page for <https://jakubprotasiewicz.com/>. Plain HTML and CSS, with no build step, runtime JavaScript, external fonts or tracking.

## Local preview

Run `python3 -m http.server 8000` from this directory, then open <http://localhost:8000>.

## Hosting

The site is ready to publish from the root of the `main` branch. Keep `CNAME` set to `jakubprotasiewicz.com` and keep `.nojekyll` for direct static publishing.

Initial deployment on 21 December 2026 was blocked: GitHub returned **Your current plan does not support GitHub Pages for this repository.** The repository is private; its visibility was not changed. DNS was not changed either. To finish publishing:

1. Use a GitHub plan that supports Pages in private repositories, or choose to make the repository public.
2. In **Settings → Pages**, enable **Deploy from a branch**, selecting **main** and **/ (root)**. Set the custom domain to `jakubprotasiewicz.com`.
3. At the DNS provider, replace the apex (`@`) A records with `185.199.108.153`, `185.199.109.153`, `185.199.110.153` and `185.199.111.153`. The observed A records were `15.197.148.33` and `3.33.130.190`, which do not point to GitHub Pages. If using `www`, set its CNAME to `sahugani100.github.io`.
4. Once DNS validates and GitHub provisions a certificate, enable **Enforce HTTPS** and verify the live site.

See [GitHub's custom-domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) for current DNS values and setup instructions.

## Editing

- `index.html`: semantic page content, SEO and social metadata, and schema.org Person data. Keep metadata consistent when changing the visible content.
- `styles.css`: colours, typography, layout and responsive styles.
- `assets/jakub-protasiewicz.jpg`: locally hosted, 400 × 400 profile photo.
- `assets/favicon.svg` and `assets/favicon.ico`: browser icons.

The hero is contained in `main`; future sections can follow it within `main` after adjusting the hero's grid wrapper as needed.
