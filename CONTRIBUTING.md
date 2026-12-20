# Contributing to ARA 2747 — Wildlife Chronicler · Bees

Thank you for improving this local-first, trilingual (EN/PT/ES) bee Wildlife Chronicler agent. Contributions should help chronicles stay dated, vivid and trustworthy across seasons.

## Before you change anything
- Open `index.html` and try English, Portuguese and Spanish.
- Read `docs/guide.md` and `examples/scenarios.md`: anchored entries, first/last phenology, timed behaviour sequences, dated corrections and permission-based quoting are the core workflow.
- Keep it local-first: no accounts, trackers, analytics, external fonts or network calls for core features. Chronicles stay on the user's device unless deliberately published.

## Making a change
1. One focused change per commit/pull request.
2. **i18n parity is mandatory.** Any user-visible string changed in one language must change in all three (EN, PT-BR, ES) in the same change, including the three READMEs. Dates, uncertainty and corrections must survive translation.
3. Prefer plain HTML/CSS/JavaScript already used; no new dependencies or build steps.
4. Chronicle honesty: label illustrative entries as examples, never backdate, never present invented dates or quotes as real, and keep observation separate from interpretation.
5. Privacy and safety: coarse locations for vulnerable nests, quote people only with permission, and include sting-allergy caution where relevant.

## Tests
Run before submitting:

```bash
node tests/run.mjs
```

All checks must pass; they verify required files (including `docs/banner.svg`, `tests/run.mjs`), trilingual content and page structure. Extend `tests/run.mjs` in the same change if you add required files or language strings.

## Commit messages and issues
Short imperative summaries, e.g. `Add phenology table template for first flights`. For content corrections, cite the date, trait or source involved. For bugs, give browser, language, steps, expected and actual behaviour.
