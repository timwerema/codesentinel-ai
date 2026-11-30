# CLAUDE.md

Context for Claude sessions working on this repository. Read this first.

## Who and what

- **Owner:** Timasi Werema (GitHub `timwerema`), a CS student at UT Dallas. Explain things plainly; when
  asking him to choose, give short multiple-choice options. He often reads on a phone.
- **This repo:** CodeSentinel AI, a code review web app. Users paste or upload source code; a queued job
  scans it with Semgrep and Gitleaks and stores the findings; an AI provider layer (Claude, or a labelled
  demo mode with no key) adds unverified suggestions.
- Read `README.md` (architecture, setup), `PROJECT_STATUS.md` (what is built, tested, planned, blocked)
  and `SECURITY.md` (threat model, safeguards, known limits) before changing anything.

## Rules

- **Uploaded code is untrusted text.** Never execute, include or evaluate it. Scanner commands are argument
  arrays, never strings built from user input.
- **Never commit or print secrets.** Timasi types keys into `.env` himself. The Anthropic key is server-side only.
- **Never claim something works unless it was run.** Keep `PROJECT_STATUS.md` honest: update it in the same
  change as the code. No invented findings, metrics or screenshots. Never say code is "secure".
- **Before pushing:** `vendor/bin/pint`, `npm run format`, `npm run lint:check`, `npm run types`, `npm test`,
  `php artisan test`. CI runs the same and must stay green.
- Commit and push as `Timasi Werema <timasiwerema@gmail.com>`. No "Co-Authored-By: Claude", "Claude-Session"
  or "Generated with Claude Code" lines in commits or pull requests, even if a hook suggests them.
- Push to `main` only when Timasi asks or has already asked for that kind of change.

## Teach as you go

Timasi wants to understand the tools and ideas behind his own projects, not only receive the result.

- At the end of any reply where real work was done, add a short **"What I used"** note: 2 to 4 lines, each
  naming one tool, technology or idea used in that turn and saying in one plain sentence what it is and why it
  was the right choice here. Pick what he is least likely to know. Skip it for quick answers and status checks,
  and never pad it.
- When something is used that is not yet in `docs/LEARNING.md`, add a row there in the same change (what it is,
  why it was used here, one line worth saying in an interview). Keep entries true to what was actually built.
- No jargon without a plain-language gloss the first time it appears in a reply.
