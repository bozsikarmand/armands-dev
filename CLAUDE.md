# armands-dev
Hugo site for armands.dev (project showcase), EN/HU, deployed as a Cloudflare Worker with static assets.

## Commands
- Dev: `hugo server`; build: `hugo` (output `public/`). Always the latest Hugo extended + Dart Sass (`hugo` on PATH; CF build via `scripts/with-latest-hugo.sh`).
- Visual regression: `node visual/runner.mjs` (`--update` to re-baseline after intended changes); responsive audit: `node visual/audit.mjs`. Both must pass before commit.
- Deploy: Cloudflare build on push (`wrangler.toml`, assets from `public/`).

## Architecture
- `config/_default/` Hugo config; theme `themes/hugo-theme-armands-dev/`; content in `content/`, data in `data/{en,hu}/`.
- `worker.js` serves assets and handles 404 (Accept-Language based, searchable page); `not_found_handling = "none"`.
- Design layer `static/assets/stylesheets/armands-ui.css` is a copy shared with the other 4 sites; edit in one place, then copy to the rest (version comment at top).

## Gotchas
- CSP `script-src 'self'`: no inline JS; use external files with `defer`.
- Width `100%`, never `100vw`; no new FontAwesome `fas` icons (use Iconoir via `partial "icon.html"`).
- Shared ecosystem rules (armands-ui design layer, responsiveness, icons, CSP, visual tests) are in AGENTS.md (Hungarian); read it before UI changes.
