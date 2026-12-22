# AGENTS.md

## Project
Vanilla HTML5 Canvas Asteroids clone. No dependencies, no bundler, no package.json, no tests or linters. Three source files:
- `index.html` — page shell with `<canvas id="canvas" width="800" height="600">` and `<script src="game.js">`
- `game.js` — entire game (classes, state, update/draw, main loop), loaded as a classic script (not an ES module)
- `favicon.svg`

## Run / verify
- Open `index.html` directly in a browser, or `npx serve .` (README says port 3000).
- No build or test command exists. Verify changes by loading the page in a browser; a syntax check with `node --check game.js` works but there is no Node runtime usage in the app.

## GitHub issues & automation
- Issue form: `.github/ISSUE_TEMPLATE/bug_report.yml` (in Spanish) requires **Resumen**, **Pasos para reproducir**, **Comportamiento esperado**, and **Entorno**, and applies the initial label `needs-triage`. `.github/ISSUE_TEMPLATE/config.yml` disables blank issues.
- `.github/scripts/triage-issue.mjs` implements the hybrid triage: it prepares compact issue input, generates/validates the `game.js` symbol map, validates AI JSON, and applies labels/body with `GITHUB_TOKEN`. Commands: `prompt`, `data`, `map`, `context`, `check`, `apply`.
- `.github/workflows/issue-triage.yml` runs on `issues: [opened]` with `contents: read` / `issues: write` and per-issue `concurrency`. It tries OpenCode enrichment with `OPENCODE_API_KEY` (optional secret) and a short model list. If the key is missing, the model fails, the quota is exhausted, or the JSON is invalid, it falls back to keyword labels (`bug`, `enhancement`, `question`, `documentation`, or `needs-triage`) and a brief notice; the job stays green. The original issue text is preserved at the top and the triage block is appended between `<!-- triage-automatico:inicio -->` / `<!-- triage-automatico:fin -->` markers; re-runs replace only that block.
- `.github/code-map.md` is generated from `game.js` with a `sha256` header. `.github/workflows/update-code-map.yml` refreshes it on pushes to `main` that change `game.js` or the triage script (this is the only workflow with `contents: write`). The triage workflow validates the cached map hash and regenerates the map on the fly if it is missing or stale.
- Do not add OIDC token exchange, GitHub App tokens, `upload-artifact`/`download-artifact`, or extra permissions to the issue-triage workflow. It must rely only on `GITHUB_TOKEN`.
- `.github/workflows/opencode.yml` is separate: it handles `/oc` and `/opencode` comments and is not part of issue triage.
- Workflow changes can be checked locally with YAML parsing (for example `npx --yes js-yaml .github/workflows/issue-triage.yml`) and `bash -n` for embedded `run` blocks; the GitHub issue-form rendering itself can only be checked after pushing to GitHub.

## Conventions & gotchas
- `game.js` is a single global script; do not add `import`/`export` or module syntax without also updating `index.html`.
- Canvas size is hardcoded twice: HTML attributes and `W`/`H` constants at top of `game.js`. Keep them in sync.
- All user-facing text (HUD, overlays, README) is in Spanish. Keep new UI strings Spanish.
- Game loop uses `requestAnimationFrame` with `dt` clamped to `0.05s`; all physics/scoring constants are per-second.
- Input is tracked by `e.code` (`ArrowLeft`, `ArrowRight`, `ArrowUp`, `Space`); `justPressed`/`pressed()` is edge-triggered, `keys` is held state. `Space` restarts from game over.
- World is toroidal via `wrap()`; entities moving near edges must wrap.
- "Velocidad" power-up: spawned with p=15% when an asteroid is destroyed; touching it sets `ship.speedTimer = 5`, multiplies thrust ×2, resets to 5 if picked again, and is cancelled on death / level change (bar in HUD while active).
- README's "Características" mentions power-ups and a shooting-star asteroid type that do not exist in `game.js` — treat `game.js` as source of truth.
