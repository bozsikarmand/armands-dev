---
title: "currio: study companion for a university degree (prototype)"
type: projects
url: /en/projects/currio/
---
A bilingual (Hungarian and English) study companion for university
curricula: per-subject guides, quizzes, flashcards, interactive algorithm
visualisations, progress tracking and a local AI tutor. The pilot covers the
Computer Science BSc programme of the University of Szeged, all six semesters,
full-time and part-time. It is not an official university site. The code is
private.

## Features

- **Programme view:** semester grids, credit summaries and a prerequisite
  map.
- **Subject pages:** what the subject covers, what it builds on, exam tips.
- **Practice:** quizzes with explanations, flashcards with SM-2 spaced
  repetition, several exercise types and step-by-step visualisations of
  sorting algorithms.
- **Progress:** a credit counter up to 180, quiz history.
- **AI tutor:** answers from the course material with sources, using
  retrieval (pgvector) and a local model through Ollama.
- **Full-text search**, light and dark mode.

## Decisions

- **Fully self-hosted:** Next.js 15, PostgreSQL 16 with pgvector and Ollama
  run in Docker Compose; no cloud service or API key is needed.
- **Content in TypeScript files**, not in the database, so it is versioned
  together with the code.
- **Language-independent flashcard keys,** so the repetition schedule
  survives a language switch.
- **The tutor degrades gracefully:** without Ollama it falls back to keyword
  search and says how to start the model.
- **Own authentication:** cookie-based JWT sessions and argon2id password
  hashes.

## Status

A prototype (version 0.1.0) with a large body of content and no automated
tests yet.
