---
title: "Personal site ecosystem"
type: projects
url: /en/projects/personal-sites/
---
armands.dev, armands.site, armands.cv, armands.blog, labs.armands.dev and
status.armands.dev are not six separate websites. They are one system with a
shared design layer, a single source of truth for the CV data, and outside
monitoring.

## The sites

- **[armands.dev](https://armands.dev)**: this project portfolio, with
  client-side search and a language-aware 404 page
- **[armands.site](https://armands.site)**: the personal landing page
- **[armands.cv](https://armands.cv)**: the interactive CV with a generated,
  print-ready PDF
- **[armands.blog](https://armands.blog)**: the blog (zzo theme fork), EN/HU,
  full-text search
- **[labs.armands.dev](https://labs.armands.dev)**: an index of experiments
  and demos, each on its own subdomain
- **[status.armands.dev](https://status.armands.dev)**: the status page for
  all of the above

All are Hugo sites, English first and Hungarian second.

## One design layer: armands-ui

[armands-ui](https://gitlab.com/bozsikarmand/armands-ui) is a Hugo theme
component, added to every site as a git submodule. It holds the design layer
in a single CSS file (tokens, the dark and light palettes, `.au-*`
primitives), the shared scripts (theme, language switch, back to top), the
Iconoir icons and the `icon.html` partial, flags, favicons, fonts, the shared
navigation, footer and social partials, and a generated share image.

- **One edit, every site.** A change is made once in armands-ui, then each
  site updates its submodule pointer. The sites keep no copies of the layer,
  scripts, icons or fonts.
- **Two ways in.** armands.dev, armands.site and labs use it as a second
  theme behind their own, so a site can override anything. The CV and the
  blog compile Sass, so they import only the mounts they need as a Hugo
  module.
- **A contract.** The layer owns the spacing, radius, type scale and colour
  tokens; the sites add their own tokens but do not override these.
- **No inline JavaScript.** The sites run with `script-src 'self'`, so all
  shared scripts are external files.

## Single source of truth

The CV content lives in `data/*.json` and drives everything: the CV page, the
two-page designed PDFs (built in CI with headless Chromium), and the blog's
about pages (synced by a GitLab pipeline).

## Shared contact pipeline

Every contact form posts to one Cloudflare Worker, which verifies a
Turnstile token and sends the message through the Zoho Mail API. No e-mail
address is exposed on the sites.

## Monitoring from outside

status.armands.dev is an instance of [Vivace](/en/projects/vivace/). The
Cloudflare Worker only displays data; it has no cron trigger. A scheduled
GitLab CI job checks eight sites, the demos included, from outside, pushes the results to the
Worker's ingest endpoint, and fails, which sends an e-mail alert, when a
check fails. Measurement and display run on separate infrastructure.

## Tested on every change

armands.dev and labs share a test setup: a visual regression test compares
screenshots at four widths in both themes with committed baselines (more
than 2% changed pixels fails), and a layout audit checks 16 widths for
horizontal overflow, header height, tap targets and form spacing. Hugo is
pinned and downloaded with a checksum check, so local, CI and Cloudflare
builds use the same version.

## Infrastructure

The sites deploy to Cloudflare on every push to GitLab. On armands.dev the Worker only serves the 404 page:
it picks the language from the path or the `Accept-Language` header and
returns the themed, searchable 404 page with a 404 status, without a
redirect. The whole system is reproducible from the repositories.
