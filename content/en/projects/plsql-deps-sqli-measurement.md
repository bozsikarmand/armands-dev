---
title: "Measuring plsql-deps' SQL-injection checker"
type: projects
url: /en/projects/plsql-deps-sqli-measurement/
---
Part of [plsql-deps](/en/projects/plsql-deps/). Its `sqli` subcommand traces
dynamic SQL — `EXECUTE IMMEDIATE`, `OPEN ... FOR`, `DBMS_SQL.PARSE`, the
`DBMS_XMLGEN` query APIs and the APEX equivalents — back to the values that
reach it, and reports where attacker-controllable input can change the statement
that runs. A checker like this is only useful if you know how often it is right.
This is a write-up of a measurement I ran to find out, and of the four fixes the
measurement produced.

## Method: label first, run second

The risk with evaluating your own tool is that you grade it on its own answers.
To avoid that, I labelled the ground truth **blind**: for each dynamic-SQL sink
I read the surrounding code and recorded a verdict — `safe`, `low`,
`second-order` or `injectable` — before looking at what the tool reported. Only
then did I run the tool and compare.

The corpus is eight open-source PL/SQL codebases of varying style and size: test
frameworks, utility libraries, an APEX security tool, and a database monitoring
package. Together they gave **212 hand-labelled sinks**. Six were labelled in
full; the two largest were sampled deterministically (a fixed random seed over a
reproducible classification of every sink), so the sample can be regenerated
exactly. A script runs the checker on each codebase and builds a confusion
matrix — expected severity against reported severity — plus recall, precision on
the `high` predictions, and exact-agreement figures.

One rule kept the exercise honest: **a security tool is judged on recall first.**
A missed injection is far worse than a false alarm, so no fix was allowed to
trade a real detection for a cleaner number.

## Baseline

The first run already showed the shape of the problem: recall was effectively
complete, but precision was mediocre. The checker missed no real injection, yet
only about **74%** of its `high` predictions were real, and exact severity
agreement sat at **75%**. The false positives were not random — they clustered,
and each cluster pointed at a specific weakness.

The run also caught a mistake of my own. I had labelled fourteen sinks in one
package as safe; the tool disagreed and called them `high`. On re-reading, the
tool was right: a public parameter was being embedded in a database-link name in
the `FROM` clause, which I had missed by looking only at the bind placeholders. I
corrected the ground truth. That the labels and the tool disagreed was exactly
what surfaced the error — the point of comparing two independent passes.

## Four fixes

1. **Conditional-compilation directives broke block parsing.** `$END` was
   tokenised as a plain `END`, so every subprogram after it lost its package
   scope — surfacing as two false-positive clusters (private helpers mistaken for
   public entry points, and degraded package-variable tracking). Fixed by
   treating directives as single tokens. `high`-recall on genuine injections rose
   from 90% to 97%.
2. **A ref-cursor overload was treated as a string sink.**
   `DBMS_XMLGEN.NEWCONTEXT`/`GETXML` have an overload whose argument is a
   compiled cursor, not a SQL string. Treating a ref-cursor value as carrying no
   string taint removed six false alarms and left the genuine string overloads
   untouched.
3. **A constant-result builder could launder argument taint.** A local helper
   that returns a fixed template — binding its arguments, not concatenating them
   — was reported `high` only because a public value was passed in. Checking the
   return first, and treating the call as safe when the return carries no taint,
   fixes the general case without weakening the concatenating one.
4. **The manual `ENQUOTE_LITERAL` idiom was not recognised.** Code often escapes
   by hand (`'...'' || replace(x, '''', '''''') || ''''`) instead of calling
   `DBMS_ASSERT`. That is a correct sanitiser, now recognised — but only when the
   quotes really are doubled; wrapping without doubling is still flagged.

The scoping fix produced the most instructive moment: correcting it *revealed* a
real false negative the bug had been hiding — a genuine injection the broken
parse had caught for the wrong reason. A detection that depends on a parser bug
is not a detection, so I kept the fix and documented the limitation rather than
preserve the accidental result.

Each fix ships with a regression test and was validated on a **ninth codebase
outside the measurement set**, to check it generalises rather than fitting the
eight I had looked at. There the parser fix corrected seventeen mis-scoped
subprograms, changed no verdicts, and independently reproduced the ref-cursor
false positive.

## Where the measurement stopped

| | Baseline | After four fixes |
|---|---|---|
| Recall on real injections | 100% | 100% |
| — of those reported `high` | 90% | 97% |
| False `high` on safe sinks | 18 | 7 |
| `high`-prediction precision | 74% | 87% |
| Exact severity agreement | 75% | 84% |

The remaining false positives share one cause, and I chose to leave it: a public
parameter reaches a local SQL builder but only ever as a bind variable or a
bounded number, never concatenated as text. Proving that requires full
interprocedural dataflow, which buys precision at the cost of recall risk — the
wrong trade for a security checker. The honest outcome is to name these as the
tool's conservative precision ceiling rather than tune them away.

## What I took from it

- **Blind labelling earns its cost.** The single most valuable result was not a
  tool fix but catching my own fourteen mislabels — which only happened because
  the labels and the tool were produced independently.
- **A clean fix can expose a hidden bug.** Removing the parser error turned an
  accidental detection into a visible false negative: progress, but only if you
  measure it and resist keeping the lucky result.
- **Precision and recall are not symmetric for security tools.** Three fixes
  removed false positives with no recall cost; the fourth false-positive class
  was left in place precisely because removing it would have put recall at risk.

The four fixes landed as separate, individually reviewable changes, each with its
own test, now merged into the tool's main branch. The measurement harness — the
labels, the comparison script and the results — is kept alongside the tool so the
numbers can be reproduced and the next change measured the same way.

## Credits

Built with AI assistance. I designed the measurement, labelled the ground truth
and reviewed every change.
