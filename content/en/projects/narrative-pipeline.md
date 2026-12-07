---
title: "Narrative Pipeline"
type: projects
url: /en/projects/narrative-pipeline/
---
A Unity package that takes the text of a narrative game from script to a
localised, tested build, with a small playable demo in English and Hungarian.

## The problem

In a narrative game the text changes until late in production, and every
change can break a translation: a line loses its translation, a longer
Hungarian sentence no longer fits its box, or a branch that nobody plays any
more ends in an error. These problems are usually found by hand, late.

## What it does

- **Stable line keys:** every line of the Ink script gets a key that survives
  edits, so a translation stays attached to its line.
- **Localisation round-trip:** the text goes out as PO files for translators
  (Poedit-friendly) and comes back into Unity's String Tables.
- **Checks:** placeholders, length limits and a TextMeshPro render check at
  every text size the game offers, so a line that overflows its box fails.
- **Playthrough tests:** every branch of every story is played automatically
  in every language; the report lists the endings and draws a scene map.
- **Translation QA:** an offline tool checks a translation against the source
  (glossary, placeholders, length, punctuation) and can ask a local model about
  address, tone and meaning. The model only reports; it never rewrites.
- **Story generator:** a model writes an Ink story from a brief, code checks
  every step, and the result goes through the same pipeline as a hand-written
  story.

Every step runs from the command line, and CI runs them on every push on both
GitHub Actions and GitLab CI.

## The demo

Two short branching stories, chosen from a story menu and played with the
keyboard or the mouse. The settings menu changes text speed and size, turns on
high contrast and switches the language; the story continues from the same
line in the new language.

## Decisions

- **Ink and PO** instead of a custom format: writers and translators keep
  tools they already know.
- **Code checks before any model:** the deterministic checks find every
  planted glossary, placeholder and length problem in the golden set with no
  false alarms; an 8B local model flagged 27 of 112 correct lines, so its
  output is a reading list, not a gate.
- **The model's part is recorded:** a generated story names the model, the
  brief and the date in its header.

## Credits

Built with an AI coding assistant (Claude Code) under my direction; I made the
decisions and reviewed and tested the result. The second story, *Night Ferry*,
was written by the story generator. Third-party parts: Ink (inkle), Unity
packages, and the Atkinson Hyperlegible Next font. The demo has no graphics or
music beyond the font.
