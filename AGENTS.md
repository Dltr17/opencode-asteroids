# AGENTS.md

## Project
Vanilla HTML5 Canvas Asteroids clone. No dependencies, no bundler, no package.json, no tests or linters. Three source files:
- `index.html` — page shell with `<canvas id="canvas" width="800" height="600">` and `<script src="game.js">`
- `game.js` — entire game (classes, state, update/draw, main loop), loaded as a classic script (not an ES module)
- `favicon.svg`

## Run / verify
- Open `index.html` directly in a browser, or `npx serve .` (README says port 3000).
- No build or test command exists. Verify changes by loading the page in a browser; a syntax check with `node --check game.js` works but there is no Node runtime usage in the app.

## Conventions & gotchas
- `game.js` is a single global script; do not add `import`/`export` or module syntax without also updating `index.html`.
- Canvas size is hardcoded twice: HTML attributes and `W`/`H` constants at top of `game.js`. Keep them in sync.
- All user-facing text (HUD, overlays, README) is in Spanish. Keep new UI strings Spanish.
- Game loop uses `requestAnimationFrame` with `dt` clamped to `0.05s`; all physics/scoring constants are per-second.
- Input is tracked by `e.code` (`ArrowLeft`, `ArrowRight`, `ArrowUp`, `Space`); `justPressed`/`pressed()` is edge-triggered, `keys` is held state. `Space` restarts from game over.
- World is toroidal via `wrap()`; entities moving near edges must wrap.
- "Velocidad" power-up: spawned with p=15% when an asteroid is destroyed; touching it sets `ship.speedTimer = 5`, multiplies thrust ×2, resets to 5 if picked again, and is cancelled on death / level change (bar in HUD while active).
- README's "Características" mentions power-ups and a shooting-star asteroid type that do not exist in `game.js` — treat `game.js` as source of truth.
