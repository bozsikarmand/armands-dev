---
title: "budapest-transit-delays-mcp"
type: projects
url: /en/projects/budapest-transit-delays-mcp/
---
A read-only MCP server that lets an AI assistant answer questions about how
reliable Budapest public transport is, from live data. It comes with an
evaluation harness that measures how well different models use it.

## Where the data comes from

The data is collected by [Budapest Transit Delays v3](/en/projects/budapest-transit-delays-v3/),
which reads the BKK GTFS-Realtime feeds every minute and aggregates delays per
line, hour and day. The MCP server only calls the public JSON API of Budapest Transit Delays.
It needs no database access, no account and no key.

## Tools

Six tools, all marked read-only:

| Tool | What it answers |
|---|---|
| `find_routes` | Finds a line by name and vehicle type |
| `get_network_overview` | Network median delay, most delayed lines, hourly trend |
| `get_line_report` | One line's daily and hourly delays, where delays build up, today's per-minute medians |
| `get_alerts` | Service alerts recorded today, optionally for one line |
| `get_live_vehicles` | Vehicles currently reporting a position |
| `get_data_quality` | Collector uptime, feed fetches, schedule resolution, upstream health |

Delays are in minutes, a negative value means early, and times are given in
both UTC and Budapest time. When a period has no data, the result says so, so
the model has no reason to guess.

The server runs over stdio, over streamable HTTP, or offline from recorded
fixtures. Python 3.12, FastMCP, httpx; responses are cached in memory for
between 30 seconds and an hour, depending on the endpoint.

## Evaluation

The golden set has 46 questions in Hungarian and English: facts, lookups,
questions with no data, and unknown lines. Expected values are not
hard-coded; each one points into the recorded fixtures, so re-recording the
fixtures keeps the expectations correct.

Each answer is checked for:

- **tool choice and arguments**
- **facts** within a tolerance
- **groundedness:** every decimal number in the answer must appear in a tool
  output
- **refusal** when there is no data, and "not found" for unknown lines
- **answer language**

The harness is now the [mcp-grounded-evals](/en/projects/mcp-grounded-evals/)
package. It works with any OpenAI-compatible endpoint. Only free options were
used: Groq's free tier and a local Ollama. Results on the 46 cases (fixtures
recorded on 1 December 2026):

| Model | Where | Passed | Median time |
|---|---|---|---|
| gpt-oss-120b | Groq | 42/46 | 14 s |
| qwen3:8b | Ollama, local CPU | 41/46 | 137 s |

## What the evaluation changed

- **Smaller responses.** The line report was about 19 KB, more than the Groq
  free tier's 8,000 tokens per minute in one request. The default is now 6
  hours and 3 stops per hour, about 5 KB.
- **Setup before models.** Some first-run failures came from the setup, not
  the models: the server instructions were not passed and the returned fields
  were not documented. Fixing both raised the two completed models by one and
  three cases.

## Tests and limits

15 tests run against the recorded fixtures with no network; CI runs ruff, mypy
in strict mode and pytest. LLM calls never run in CI. The answers are only as
good as the Budapest Transit Delays data: the collector had outages in late November 2026,
and stop-level delays exist only from 30 November 2026.

## Credits

Built with Claude Code. I designed the tools and the evaluation method and
reviewed every change.
