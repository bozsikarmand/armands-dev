---
title: "apex-altcha-plugin"
type: projects
url: /en/projects/apex-altcha-plugin/
---
An Oracle APEX page item plug-in that protects forms from automated
submissions without a third-party CAPTCHA service. The database issues a
signed SHA-256 puzzle, the browser solves it in a fraction of a second, and
the item's validation checks the proof of work, the signature, the expiry
and single use. It uses the [ALTCHA](https://altcha.org) v1 payload format.

## Why

reCAPTCHA and hCaptcha send visitor data to a third party and need consent
in the EU. Proof of work runs entirely inside the APEX instance: no cookies,
no tracking, no image puzzles.

## Decisions

- **HMAC without DBMS_CRYPTO.** HMAC-SHA256 is built from `STANDARD_HASH`
  and `UTL_RAW`, so the parsing schema needs no extra grant. A plug-in meant
  to be imported with a few clicks should not need a DBA.
- **Stateless until submit.** Challenges are signed, not stored. A forged
  challenge fails the signature check; a changed expiry fails the hash check.
  Accepted signatures go into a small table until they expire, so a
  solution works once.
- **Own widget, not the ALTCHA web component.** About 140 lines of
  JavaScript, so the item behaves like any APEX item: page submit, theme
  error display, text messages for translation. The search runs in a Web
  Worker, with a main-thread fallback when the Content Security Policy
  forbids `blob:` workers.

## Tests

- **29 PL/SQL tests:** SHA-256 and HMAC known-answer vectors (FIPS 180-2,
  RFC 4231), issue, solve, tampered payloads, expiry and replay.
- **Node tests:** the browser solver.
- **CI:** runs everything against Oracle Database 23ai Free and checks that
  the generated plug-in file matches the sources.
- **Browser test:** a Playwright run on a real APEX login page found a bug
  the unit tests could not. APEX shows validation errors without reloading
  the page, so the widget kept a spent solution. It now fetches a fresh
  challenge after every submit.

## Limits

Proof of work raises the cost of each submission; it does not tell humans
from machines. On a login page it belongs next to APEX's login throttling.

More in the blog post: [A proof-of-work CAPTCHA for Oracle APEX](https://armands.blog/en/posts/altcha-proof-of-work-captcha-for-oracle-apex/).

## Credits

Built with Claude Code. I designed the plug-in and reviewed every change.
