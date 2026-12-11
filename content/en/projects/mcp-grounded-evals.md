---
title: "mcp-grounded-evals"
type: projects
url: /en/projects/mcp-grounded-evals/
---
A Python package and CLI that measures how well a language model uses an MCP
server. Every check is deterministic: answers are compared with the server's
recorded data, not graded by another model. Install it with
`pip install mcp-grounded-evals`.

## Why

An MCP server can return correct data while the model still picks the wrong
tool, passes the wrong arguments or invents a number. An LLM judge is slow,
costs money and can be wrong in the same way. The checks here are plain code,
so a result can be rescored and reproduced.

## How it works

A suite file names the server, the golden set and the reference data. The
server can run in process, over stdio or over HTTP. Expected values are not
written into the golden set; each one points into the recorded data
(`file.key|0`), so re-recording the data keeps the expectations correct.

Each answer is checked for:

- **tool choice and arguments**
- **facts** within a tolerance, also derived values such as counts and ratios
- **groundedness:** every decimal number in the answer must appear in a tool
  output
- **refusal** when there is no data, and "not found" for unknown names
- **answer language** (Hungarian and English built in)

## Commands

- `validate`: checks the golden set against the schema and the reference
  data before any model runs.
- `run`: runs the suite against any OpenAI-compatible endpoint (Groq, Ollama,
  Gemini, OpenAI, OpenRouter), with a cache keyed on the model, the case and a
  fingerprint of the server code and data.
- `rescore`: scores stored answers again after a check changes, without new
  model calls.
- `report`: Markdown tables per model and per check.

A scripted model replays fixed tool calls and answers, so CI tests the whole
pipeline without an LLM. Plugins add project-specific computed values, display
names and setup.

## Results

The bundled weather example has 12 cases and runs offline:

| Model | Where | Passed |
|---|---|---|
| gpt-oss-120b | Groq | 10/12 |
| qwen3:8b | Ollama, local CPU | 10/12 |

Both models fail the two unknown-city cases: they say there is no data
instead of saying the city does not exist.

## First user

The evaluation of [budapest-transit-delays-mcp](/en/projects/budapest-transit-delays-mcp/) began as
a project-specific harness and became this package. That repository now keeps
only its golden set (46 cases), a suite file and a plugin. Rescoring its stored
results gives the same scores as the original harness.

## Limits

Only decimal numbers are checked for groundedness, because integers are too
often harmless (counts, years, line numbers). The "no data" and "not found"
phrase lists are heuristics, which a suite can extend. Models without tool
calling cannot be evaluated.

## Tests

26 tests; CI runs ruff, mypy in strict mode, pytest, and a scripted run of the
example on Python 3.12 and 3.13. Releases go to PyPI through trusted
publishing.

## Credits

Built with Claude Code. I designed the checks and the suite format and
reviewed every change.
