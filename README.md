**English** · [Magyar](README.hu.md)

# armands.dev

Project portfolio of Armand Viktor Bozsik: <https://armands.dev>.
Static [Hugo](https://gohugo.io) site (English default, Hungarian second) with
project pages and client-side search, served by a Cloudflare Worker with static
assets. The Worker (`worker.js`) only serves the language-aware 404 page.

**Status:** active; first commit in 2019, latest changes in 2026.

## Features

- **Project pages:** 26 projects in each language under
  `content/{en,hu}/projects/`, with cards from `data/{en,hu}/projects.json`
  and a category filter (`static/assets/scripts/project-filter.js`).
- **Search:** Hugo emits a per-language `searchindex.json` (custom
  `SearchIndex` output format); the 404 page searches it with Fuse.js.
- **Language-aware 404:** `worker.js` picks the language from the path
  (`/en/`, `/hu/`) or, for root paths, from `Accept-Language`, and returns the
  themed 404 page with status 404, without a redirect.
- **Contact form:** posts to the armands.site Worker, protected by Cloudflare
  Turnstile.
- **3D extras:** a particle hero (`hero3d.js`) and laptop/phone mockups that
  load only on click (`mockup-loader.js`), so they do not slow the first paint.
  three.js is self-hosted under `static/assets/vendor/`.
- **Security headers:** strict Content Security Policy (`script-src 'self'`,
  no inline scripts), HSTS and related headers in `static/_headers`. The root
  path redirects to `/en/` with a 301 (`static/_redirects`).
- **Shared UI:** navigation, footer, icons (Iconoir) and the design layer come
  from the [armands-ui](https://gitlab.com/bozsikarmand/armands-ui) submodule.

## Quick start for reviewers

Requirements: Git, Node.js 20+ and npm, on Linux x64/arm64
or macOS (the build script downloads the matching Hugo binary).

```sh
git clone --recursive https://gitlab.com/bozsikarmand/armands-dev.git
cd armands-dev
npm install                 # playwright-core + jpeg-js, for the tests only
npm run build               # pinned Hugo extended -> public/
npm run serve               # http://localhost:1313/en/
npm run setup:browser       # one-off: Playwright's headless Chromium (~100 MB)
npm test                    # visual regression + responsive audit
```

- **Hugo version:** pinned in [`.hugo-version`](.hugo-version) (Dart Sass in
  `.dart-sass-version`). `scripts/with-latest-hugo.sh` downloads exactly that
  version into `.tools/` (checksum-verified, cached) and runs the given
  command with it; every npm script goes through it. A Hugo on your `PATH` is
  not used. Writing `latest` into the file restores the old "newest release"
  behaviour.
- **Forgot `--recursive`?** Run `git submodule update --init --recursive`
  (the build script also does this when `themes/armands-ui` is empty).
- **Tests:** `npm run test:visual` builds into `public-visual/`, serves it on
  `127.0.0.1:8791` and compares screenshots (4 widths × 2 themes per page)
  with the committed baselines in `visual/baseline/`; more than 2% changed
  pixels fails. `npm run test:audit` (port 8792) checks layout invariants
  (no horizontal overflow, header height, menu button, form spacing, tap
  targets) over 16 widths. Run them one at a time. After an intended visual
  change: `npm run test:visual:update`, review the images, commit them.
  The baselines were recorded with the pinned Hugo and Playwright's headless
  Chromium on Linux; other OSes or browsers may render fonts slightly
  differently. `CHROMIUM_PATH=/path/to/chrome` overrides the browser.

### What only works on Cloudflare

- **Contact form:** posts to the armands.site Worker
  (`https://armands.site/api/contact`), which accepts only the production
  origins. Locally the form renders but cannot send.
- **404 handling:** done by `worker.js` (`not_found_handling = "none"`);
  `npm run serve` shows Hugo's own 404 behaviour instead. To run the Worker:
  `npm run build && npx wrangler dev`.
- **Deploy:** Cloudflare Workers Builds, triggered by pushes to the GitLab
  repository. Build command: `bash scripts/with-latest-hugo.sh hugo`,
  then `wrangler deploy` with [`wrangler.toml`](wrangler.toml) (assets from
  `public/`).

## Structure

| Path | Contents |
|---|---|
| `config/_default/` | Hugo configuration, languages, menus |
| `content/{en,hu}/projects/` | project pages |
| `data/` | project card data |
| `themes/hugo-theme-armands-dev/` | site layouts (incl. search index) and i18n |
| `themes/armands-ui/` | shared UI component (git submodule, [armands-ui](https://gitlab.com/bozsikarmand/armands-ui)); this site is its reference consumer |
| `static/` | site-specific CSS, JS and images |
| `worker.js`, `wrangler.toml` | Cloudflare Worker |
| `visual/` | visual regression runner, responsive audit, baselines |
| `scripts/with-latest-hugo.sh` | pinned Hugo + Dart Sass download and wrapper |

Contributor notes for the whole armands ecosystem (in Hungarian) are in
[AGENTS.md](AGENTS.md).

## Licence

- **Code** (layouts, styles, scripts, configuration): MIT, see [LICENSE](LICENSE).
- **Content** (texts under `content/`, photos, drawings, other media): all rights reserved by the respective authors; not covered by the MIT licence.

## Author

Armand Viktor Bozsik – <https://armands.dev>
