# Herc Performance

Marketing website for **Herc Performance** — a strength, HIIT, and conditioning gym in Concepcion Uno, Marikina City — plus the preserved source of a future member-management system.

> Strong as HERC. Strength · HIIT · Conditioning

```
site/         → the public website (deploy this)
dashboard/    → PHP QR-attendance & membership system, preserved for future development (NOT deployed)
CONTENT.md    → every business fact on the site, real vs. placeholder, and where to replace it
```

## The website (`site/`)

Pure HTML/CSS/JS. No build step, no framework, no backend, no version control tooling.

**Run locally**

```sh
cd site
python -m http.server 8080
# open http://localhost:8080
```

(Or point any static server — Laragon, `php -S`, etc. — at the `site/` folder.)

**Deploy**

Upload the contents of `site/` to any static host:

- **Cloudflare Pages (direct upload):** dashboard → Workers & Pages → Create → Pages → *Upload assets* → drag the `site/` folder in. Security headers and asset caching are handled by `site/_headers`.
- Any other static host (Netlify drop, shared hosting, etc.) works the same way — the folder is self-contained.

Only `site/` is published; `dashboard/` never ships.

## Brand

- Logo source: `site/assets/img/herc-logo.jpg` (black & white circular H-bolt mark). `logo.svg` / `favicon.svg` are vector recreations; favicons and the OG image are generated from the JPG.
- Palette: warm monochrome (near-black ink, paper white) with a single **volt yellow** accent. See `.impeccable.md` for the full design context.

## Before launch

- Replace every placeholder fact listed in [`CONTENT.md`](CONTENT.md) (domain, Messenger link, hours, rates, real photography).
- Replace the placeholder photography in `site/assets/img/` with real gym photos when available (keep the same filenames and rough dimensions; grayscale them for the monochrome look).

## The dashboard (`dashboard/`)

A complete PHP application (QR check-in, attendance tracking, member management, admin dashboard) kept intact for a future phase. It is not wired to the website in any way.

To revive it later:

```sh
cd dashboard
composer install            # restores vendor/ from composer.lock
cp .env.example .env        # then fill in real values
# import database/schema.sql into MySQL, serve public/ with PHP 8+
```

See `dashboard/docs/` for its original documentation.
