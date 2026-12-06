# armands-dev
Hugo site for armands.dev (project showcase), EN/HU, deployed as a Cloudflare Worker with static assets.

## Commands
- Dev: `hugo server`; build: `hugo` (output `public/`). Always the latest Hugo extended + Dart Sass (`hugo` on PATH; CF build via `scripts/with-latest-hugo.sh`).
- Visual regression: `node visual/runner.mjs` (`--update` to re-baseline after intended changes); responsive audit: `node visual/audit.mjs`. Both must pass before commit.
- Deploy: Cloudflare build on push (`wrangler.toml`, assets from `public/`).

## Architecture
- `config/_default/` Hugo config; theme `themes/hugo-theme-armands-dev/`; content in `content/`, data in `data/{en,hu}/`.
- `worker.js` serves assets and handles 404 (Accept-Language based, searchable page); `not_found_handling = "none"`.
- Shared UI (design layer `armands-ui.css`, shared JS, Iconoir icons + `icon.html`, flags, favicons, fonts, nav/footer/social partials) comes from the `armands-ui` git submodule at `themes/armands-ui` (`theme = [site theme, "armands-ui"]`); edit it in the armands-ui repo, then `git submodule update --remote themes/armands-ui` and commit the pointer. Nav/footer are driven by `config/_default/menus.toml` + `[params.armandsUI]`. After cloning: `git submodule update --init`.

## Gotchas
- CSP `script-src 'self'`: no inline JS; use external files with `defer`.
- Width `100%`, never `100vw`; no Font Awesome: all icons, brand icons too, are Iconoir/Simple Icons SVGs via `partial "icon.html"`.
- Shared ecosystem rules (armands-ui design layer, responsiveness, icons, CSP, visual tests) are in AGENTS.md (Hungarian); read it before UI changes.
- Licence: code MIT, content all rights reserved (`LICENSE`); footer licence line via `[params.armandsUI.footer] license`. Hungarian name order: "Bozsik Armand Viktor" (`[hu.params.armandsUI.footer] owner`).
