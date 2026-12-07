---
title: "AI Database Insights"
type: projects
url: /en/projects/ai-db-insights/
---
An Oracle APEX application that lets users ask questions about a database in
plain language, and doubles as a security lab for authentication and
data-protection features. 28 pages plus 4 login pages; the whole stack runs
locally in containers (Oracle AI Database 26ai Free, ORDS, APEX 26.2).

## Ask the Data: an LLM behind guardrails

A user types a question such as "total revenue per store". An LLM turns it
into SQL, the app runs it, shows the first 50 rows and answers in one
sentence. The model is never trusted blindly; every statement passes layered
checks in a PL/SQL package:

1. **Intent guard**: questions asking for destructive actions never reach the model.
2. **Constrained prompt**: the model sees only the documented schema and the rules (SELECT only, one statement, row limit).
3. **Safety check**: the output must start with `SELECT` and contain no DML, DDL or grant keywords.
4. **Row limit** enforced on the query.
5. **Parse check** with `DBMS_SQL` before it runs.
6. **Fallback**: if the model is unreachable or a check fails, a deterministic keyword search runs, and the page says which path answered.

Every question is logged and can be reviewed.

## Security lab

- TOTP multi-factor authentication, with a fresh second factor on every sign-in
- Recovery-code login
- Argon2 password hashing, a strong-password generator and precise
  change-password diagnostics
- `DBMS_CRYPTO` encryption demo, breach check and a proof-of-work demo
- Access control, audit explorer and event log

## Operations module

Animal transport coordination: helper self-registration with a verification
gate, an animal registry, transport dispatch, and a route planner that chains
helpers' routes and snaps them to real roads with OSRM.

## Tech stack

Oracle APEX (APEXlang split export), PL/SQL packages, `DBMS_SQL`,
`DBMS_CRYPTO`, `APEX_AI.GENERATE` through an OpenAI-compatible service
(Groq), OSRM; PL/SQL tests for the guardrails and the library the app uses.
