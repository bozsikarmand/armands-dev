---
title: "budapest-transit-delays-wp"
type: projects
url: /en/projects/budapest-transit-delays-wp/
---
A WordPress plugin that shows how punctual Budapest public transport lines
are. It reads the public API of [Budapest Transit Delays v3](/en/projects/budapest-transit-delays-v3/)
and renders two blocks: one for a single line and one for the whole network.

![The overview block, a tram line and a bus line on a WordPress page](/assets/images/projects/budapest-transit-delays-wp.webp)

## What it shows

- **Line reliability:** the share of observations 5 minutes or more late, the
  mean delay, the median and 90th percentile of the latest hour, an hourly
  median chart and the stops with the highest mean delay. Window: 1–72 hours.
- **Transit network now:** the network median delay, how many lines run late,
  the vehicle positions this minute, the worst line and the collector's
  uptime, with a 24-hour trend.

Both are also shortcodes (`[kesesfigyelo_line line="1"]`,
`[kesesfigyelo_overview]`). WP-CLI commands check the API, print a line's
figures and refresh the cache. A line can be given by its short name (`1`,
`M2`, `7E`) or by its BKK route id.

## Design

- **Rendered on the server, no front-end JavaScript.** Visitors get HTML with
  an inline SVG chart. The API is called from the server, so visitors' IP
  addresses do not reach it.
- **The last good copy survives an outage.** Responses are kept in transients
  for a day and refreshed after the API's own cache lifetime (1 minute for the
  overview, 5 for a line, 60 for the route list). If a refresh fails, the old
  copy is shown with a notice. A 30-second lock stops parallel page views from
  refreshing the same key.
- **Errors are for editors.** Visitors see nothing when there is no data;
  editors see the reason.
- **No build step.** The editor script uses WordPress's `wp.*` globals. A REST
  endpoint, open to editors only, feeds the line picker.

## Tests

- 27 PHPUnit tests on the classes that do not need WordPress: API client,
  cache, statistics, route resolution and HTML escaping. They run on PHP
  8.1–8.4 on GitHub Actions and GitLab CI.
- WordPress Coding Standards and PHPCompatibilityWP; WordPress's Plugin Check
  finds no errors in the release zip.
- By hand on WordPress 7.2 with `WP_DEBUG` on: both blocks in the editor and on
  the page, the shortcodes, the WP-CLI commands, the Hungarian translation and
  the uninstall clean-up.

## Try it

`./bin/demo.sh` in a clone starts WordPress with the plugin and a demo page in
Docker; `./bin/demo.sh stop` removes it. On an existing site, upload the zip
from the [release page](https://github.com/bozsikarmand/budapest-transit-delays-wp/releases).

## Limits

The data covers what BKK's real-time feed reports; some metro lines report
little or nothing. The plugin is not in the WordPress.org directory yet.

## Credits

Built with Claude Code. I designed the plugin and reviewed every change.
