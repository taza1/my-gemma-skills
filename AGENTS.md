# AGENTS.md — My Gemma Skills (`taza1/my-gemma-skills`)

Personal skills library for **Google AI Edge Gallery** (on-device Gemma on Android), Apache-2.0 licensed.

## Commands

- **Build skills output (`skills/`):**
  ```bash
  npm run build
  ```
- **Build + unit tests:**
  ```bash
  npm test
  ```
- **Live smoke tests (hits real endpoints — weather, currency, news, github-status):**
  ```bash
  npm run smoke:live
  ```

## Architecture Map

- `src/skills/` — Authoritative skill source files (edit here).
- `src/shared/` — Shared helpers inlined into built skills at build time by `scripts/build.js`.
- `skills/` — **Generated output** loaded by Google AI Edge Gallery (**do not edit by hand**; run `npm run build`).
- `scripts/build.js` — Build pipeline.
- `tests/` — Automated Node test suite (`tests/*.test.js`) and live smoke tests (`tests/live/*.live.js`).
- `CATALOG.md`, `PROJECT-STATUS.md`, `site.config.json`, `docs/` — Skill catalog URLs, test status, installation, and on-device testing checklists.

## Guardrails

- **Never hand-edit `skills/`:** Always edit `src/skills/` or `src/shared/` and run `npm run build` so generated output stays in sync.
- **Run `npm test` before PR:** Ensure the build and all unit tests pass cleanly before opening a PR.
- **Keep `CATALOG.md` and `PROJECT-STATUS.md` accurate** when adding, renaming, or updating skills.
- **No secrets:** Keep personal API keys or tokens out of skill sources, `site.config.json`, and tests.
