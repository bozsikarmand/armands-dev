---
title: "budapest-transit-delays-n8n"
type: projects
url: /en/projects/budapest-transit-delays-n8n/
---
An n8n workflow that watches chosen Budapest transit routes and sends a push
notification through [ntfy](https://ntfy.sh) when they run late, when they
recover, and when a BKK notice mentions them. The data comes from the public
API of [Budapest Transit Delays v3](/en/projects/budapest-transit-delays-v3/).

## How it works

Every 5 minutes the workflow reads the route list, the current BKK notices
and the per-minute median delay of each watched route. A Code node takes the
median of the newest 5 minutes with data and compares it with the threshold
(default 180 s). It reports each event once: a route that stays late is not
repeated, and recovery needs the delay to fall below two thirds of the
threshold, so the alert does not flap. The state lives in the workflow's
static data.

## Decisions

- **Logic outside the editor.** The decision logic is a pure function in
  `src/evaluate.js`, with unit tests. A build script embeds it in the Code
  node, so the workflow file is generated and CI checks that it matches.
- **No data is not recovery.** A route whose newest minute is older than
  10 minutes keeps its previous state.
- **Quiet first run.** The first run only records the notices already out,
  so publishing the workflow does not replay the whole day.

## Tests

- **Unit tests:** delay and recovery with hysteresis, stale and sparse data,
  notices, Hungarian and English texts.
- **End to end:** n8n 3.5.5 and ntfy in Docker. The workflow is published with
  a 1-minute schedule; after four runs every notification must have arrived
  exactly once, which proves that the state survives between runs.
- **What the test found:** the API's minute keys are in UTC, not Budapest
  time. With local time the workflow saw every route as stale and stayed
  silent.

## Credits

Built with Claude Code. I designed the workflow and reviewed every change.
