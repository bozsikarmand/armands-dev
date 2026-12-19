---
title: "plsql-deps"
type: projects
url: /en/projects/plsql-deps/
---
A command-line tool for Oracle PL/SQL schemas and the APEX applications built
on them. Before a change goes out it answers three questions: what does this
affect, what does nothing use, and where can user input reach dynamic SQL.

## Why not the data dictionary alone

Oracle already records object-level dependencies. It does not record **which
subprogram** calls or reads what, or **what the APEX application and the
scheduler jobs reference**. plsql-deps adds both:

| Source | Edge |
|---|---|
| `DBA_DEPENDENCIES` | object depends on object |
| PL/Scope `DBA_IDENTIFIERS` | subprogram calls subprogram |
| `DBA_IDENTIFIERS` + `DBA_STATEMENTS` | subprogram reads or writes a table |
| `DBA_SCHEDULER_JOBS` | job runs a subprogram |
| APEX export | page, process or region references an object |

On the [Budapest Transit Delays APEX edition](/en/projects/budapest-transit-delays-apex/) schema
(14 packages, 28 tables, 9 views, 9 scheduler jobs, a 12-page APEX app),
changing one table affects 13 units; object-level dependencies alone would
report 27.

## Commands

- `snapshot`: saves the dictionary metadata to a JSON file, so the rest runs
  without a database.
- `impact OBJECT[.SUBPROGRAM]`: what is affected, with a depth limit.
- `graph`: JSON, Mermaid, DOT or a self-contained HTML page, at object or
  subprogram level.
- `unused`: objects and subprograms nothing references, as review candidates.
- `sqli`: dynamic SQL injection finder (new in 0.2.0).

APEX input can be the readable `.apx` export (APEX 24.2+) or the classic split
export.

## The `sqli` command

It finds `EXECUTE IMMEDIATE`, `OPEN ... FOR`, `DBMS_SQL.PARSE`, `APEX_EXEC`
and APEX "function body returning SQL", and traces each part of the SQL text
back through local variables and assignments.

| Where the value comes from | Severity |
|---|---|
| Parameter of a public subprogram | high: any caller decides the SQL text |
| APEX session state (`:P1_X`, `V('P1_X')`, `&P1_X.`) | high: the user types it |
| Parameter of a private or nested subprogram | follows its callers; low if every caller passes a constant |
| Value read from a table or cursor | medium: second-order injection |
| Object name from a dictionary view | low |
| Implicit date conversion | low: lateral injection through the NLS format |

- **Sanitisers** such as `DBMS_ASSERT.ENQUOTE_LITERAL`, `SIMPLE_SQL_NAME` and
  `APEX_ESCAPE.ENQUOTE_LITERAL`, literals and bind variables count as safe.
  `DBMS_ASSERT.NOOP` is reported, because it checks nothing.
- **APEX substitutions:** an `&ITEM.` string inside PL/SQL or SQL is high,
  with the advice to use the bind variable `:ITEM`.
- **Reachability:** with a snapshot, each finding lists the APEX components
  and scheduler jobs that reach it through the call graph.
- **Output:** text, JSON or SARIF 2.1.0, with `--fail-on` for CI gates; the
  README shows an upload to GitHub code scanning.

On the Budapest Transit Delays schema it reports one finding: a nested batch-delete
helper whose six call sites all pass constants. The bundled demo package
gives 10 findings: 6 high, 2 medium, 2 low.

I measured `sqli` against eight open-source PL/SQL codebases with blind-labelled
ground truth; the write-up and the four fixes it produced are in
[Measuring the `sqli` checker](/en/projects/plsql-deps-sqli-measurement/).

## Limits

`sqli` is a static check with a small PL/SQL reader, not a full parser or a
data-flow engine. It follows values within one source unit, and values passed
between packages are not followed. Dynamic SQL is invisible to the dictionary,
so `unused` lists candidates, not verdicts. The findings are review items.

## Tests

The tests run on a fixture schema with no database; an integration suite runs
against an Oracle AI Database 26ai Free container. CI runs ruff, mypy in
strict mode and pytest.

## Credits

Built with AI assistance. I designed the analysis and reviewed every change.
