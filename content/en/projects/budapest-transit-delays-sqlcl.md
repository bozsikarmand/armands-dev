---
title: "Budapest Transit Delays: SQLcl Projects and CI/CD"
type: projects
url: /en/projects/budapest-transit-delays-sqlcl/
---
The [Oracle APEX edition](/en/projects/budapest-transit-delays-apex/) of the
transit delay tracker, managed as a SQLcl project. The schema and the APEX app
live in git as source. Every change goes through a feature branch and a
versioned release, and Liquibase deploys it. CI proves each commit on an empty
database.

## Lifecycle

| Step | Tool | Result |
|---|---|---|
| Change the development schema | SQL, App Builder | |
| `project export` | SQLcl | one file per object in `src/`, the app in APEXLang |
| `project stage` | SQLcl | changesets for the branch, diffed against `main` |
| `project stage add-custom` | SQLcl | hand-written data changes |
| `project release` | SQLcl | a frozen, numbered release in `dist/` |
| tag `vX.Y.Z` | git, GitHub Actions | CI, then a GitHub Release with the artifact |

## What CI checks

1. **Fresh install.** Starts Oracle Database Free, ORDS and APEX from
   scratch and deploys the commit to an empty schema. Then it runs the PL/SQL
   test suite and checks over HTTP that the app answers.
2. **Upgrade.** Deploys the previous release, then the commit on top, and
   runs the same tests.
3. **Drift.** Exports the upgraded schema and fails if the source in git
   changes. The database built from the release history must equal the
   source.

## Decisions

- **Seeds are custom changesets, not data export.** The configuration table
  holds an API key, and data export cannot leave out rows.
- **Provisioning is not application code.** The user, its grants, the network
  ACL and the APEX workspace are set up before a deploy and kept out of the
  export.
- **Scheduler jobs are released disabled.** A deploy never starts calls to
  external APIs.
- **Every SQLcl session runs in UTC.** Job start dates are exported without a
  time zone. A deploy and an export in different zones moved them by an hour;
  the drift check found it.

## Weekly PDF report

Release 1.2.0 added a PDF report rendered by APEX Office Print (AOP), from a
Word template and a SQL data source.

- **The schema does not depend on AOP.** AOP is commercial and stays out of the
  repository. The package calls it with dynamic SQL, so the schema compiles and
  CI runs without it.
- **One render a day.** The app is public and the free AOP plan has a monthly
  quota, so the first request of a day renders the PDF and the rest are served
  from a cache table.
- **CI cannot see the AOP call.** Release 1.2.0 passed every check and still
  failed on the first call with a real key. Release 1.2.1 fixed it through the
  same lifecycle.

## AI-assisted work

The repository was built with Claude Code. The agent ran SQLcl, wrote the
changesets and the CI, and made mistakes that the checks caught before
anything was pushed. Examples are a comment line that Liquibase read as a
changeset header, the time-zone shift, and hand-written APEXLang that drifted
on every fresh deploy. The agent works only on a local stack, a release is
tagged only after the checks pass, and a person reviews before any push. The
repository documents each finding.
