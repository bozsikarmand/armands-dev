---
title: "Budapest Transit Delays: accessibility case study"
type: projects
url: /en/projects/budapest-transit-delays-a11y/
---
An accessibility audit and remediation of the Budapest Transit Delays v2 web application
(Laravel, 9 pages, Chart.js charts, a Leaflet map and an AI assistant). The
goal is WCAG 2.2 AA on every page, in both the light and the dark theme, and
keeping it that way with automated checks on every push.

## Starting point

An axe-core scan of the live site with real data found three kinds of serious
issues:

| Rule | WCAG | Elements | Pages |
|---|---|---|---|
| Target size | 2.5.8 | 1076 | map |
| Colour contrast | 1.4.3 | 46 | all 9 |
| Scrollable region not focusable | 2.1.1 | 4 | 2 |

Reading the code showed more than the scanner could see: no skip link and no
consistent focus indicator, an AI dialog that neither received nor kept focus,
a home page that reloaded itself every minute even while someone was typing,
an uptime counter updating every 50 ms with no way to pause it, charts and a
map with no text equivalent, and a line selector that loaded a new page as
soon as an option was chosen.

## What changed

- **Colour:** a separate text colour for the brand (`#0f766e` light,
  `#5eead4` dark) and darker status colours, so every text passes 4.5:1 in
  both themes.
- **Navigation:** skip link, `aria-current` on the active page, a menu button
  that reports its state and returns focus on Escape, a visible 3 px focus
  outline everywhere.
- **AI assistant dialog:** proper dialog semantics, focus moves in and stays
  in, Escape closes it and returns focus, answers are announced through a
  polite live region, the input has a label.
- **Timing:** no automatic reload while the page is visible; a refresh link
  shows when the data was loaded; with reduced motion the counter updates once
  a second.
- **Charts and map:** every chart has a data table below it, the map has
  per-stop and per-line tables with the status written out in words, vehicle
  markers are 24 × 24 px and the thousands of markers stay out of the tab
  order because the tables offer the same information.
- **Forms:** choosing a line no longer submits the form on its own.

## What only the screen reader showed

After the automated checks I went through the site by hand with the Orca
screen reader. It surfaced four problems no scanner reported:

- The home page reloaded itself every minute and cut Orca off mid-sentence.
  The first fix paused the reload only while typing or with the dialog open,
  but a browser cannot tell that a screen reader is reading. The automatic
  reload is now gone while the page is visible.
- The number cards were read as one block of text, every label twice. They
  are now a list with headings.
- Decorative icons and long decimals were read out literally.
- Charts were not read at all, and the collapsible data table would not open.
  Every chart now has a text summary (lowest, highest and latest value), and
  the data table opens with a button that reports its state.

## Keeping it fixed

Two Playwright scripts run in GitHub Actions on every push, against the app
started in Docker:

- `audit.mjs` runs axe-core on all 9 pages in both themes and fails the build
  on any serious or critical issue;
- `keyboard.mjs` checks the skip link, the dialog focus trap, Escape and focus
  return, and the mobile menu.

## Result

| | Before | After |
|---|---|---|
| Serious axe issues, local instance | 42 | 0 |
| Serious axe issues, live site | 1126 | 0 (with 702 vehicles and 552 stops on the map) |
| Keyboard checks passing | | 13 of 13 |

The full audit, with every fix mapped to its WCAG criterion, is in
`docs/a11y/baseline.md` in the repository.

Built with AI assistance (Claude Code): I chose the scope and the fixes and
reviewed every change.
