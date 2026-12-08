---
title: "BlockPortal: block-editor portal in Oracle APEX (prototype)"
type: projects
url: /en/projects/blockportal/
---
An Oracle APEX 26.2 portal application whose pages are built with a
Gutenberg-style block editor inside the app: an app that demos itself. The
code is private; its open-source counterpart is
[openportal](/en/projects/openportal/).

## How it works

A visitor sees a finished sample intranet. Signed in as a developer, anyone
can add blocks, drag them, change their settings and publish a new version.
Adding a new block type is one PL/SQL procedure, the APEX counterpart of a
WordPress plugin block.

- **Pages are rows.** Pages, blocks and their JSON settings are stored in
  tables; one dynamic APEX page renders every page onto the Universal Theme
  grid through a PL/SQL renderer.
- **Draft and published** states, with version snapshots for rollback.
- **Query library:** charts and reports read only queries registered by the
  developer.

## Decisions

- **A curated block library, not full Gutenberg:** a general page builder
  inside APEX would be an operational burden; a fixed set of block types with
  JSON settings is enough for a portal.
- **Users never write SQL or HTML.** They pick from registered block types
  and approved queries.
- **The app is kept in the textual `.apx` format**, so every change is a
  readable diff.
- **A lesson learned:** an APEX Ajax callback whose PL/SQL does not compile
  returns an empty HTTP 200 response, not an error.

## Status

A working demo application without automated tests. The next idea is to
compile the blocks into native APEX pages.
