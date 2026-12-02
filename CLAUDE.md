# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JavaScript Tetris clone (HTML5 Canvas + CSS). No dependencies, no `package.json`, no build step, no test suite, no linter. The README and all user-facing UI text are in Spanish; keep new UI strings in Spanish.

## Running

Open `index.html` directly in a browser, or serve the folder statically (recommended):

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

Verification is manual: play in the browser and check the devtools console.

## Architecture

Three files: `index.html` (DOM, `#board` canvas, side panel, overlay), `style.css` (dark theme), and `game.js` (all logic, one script with module-level mutable state, loaded via plain `<script>`, `'use strict'`, no modules).

Key ideas in `game.js`:

- **Cell values double as piece type and color index.** `board` is a `ROWS × COLS` matrix of `0` (empty) or `1–7`. Each shape in `PIECES[type]` is a square matrix filled with its own type number, and `COLORS[n]` maps that number to a color. Index `0` of both `PIECES` and `COLORS` is `null`. Adding a piece means updating both arrays and the `* 7` in `randomPiece()`.
- **Pieces** are `{ type, shape, x, y }`. Rotation is `rotateCW` (transpose + reverse), and `tryRotate` applies simple horizontal wall kicks `[0, -1, 1, -2, 2]` (not SRS).
- **`collide(shape, ox, oy)`** is the single legality check used for movement, rotation, ghost projection (`ghostY`), spawning (game over), and gravity. Cells with `y < 0` are allowed.
- **Lock flow:** `lockPiece()` → `merge()` → `clearLines()` (updates score, level, `dropInterval`) → `spawn()` (promotes `next` to `current`, and calls `endGame()` if the new piece collides).
- **Game loop:** `loop(ts)` runs on `requestAnimationFrame`, accumulates `dropAccum`, and applies gravity when it reaches `dropInterval`. Speed is `max(100, 1000 - (level - 1) * 90)` ms and the level goes up every 10 lines. Pause and game over cancel `animId`. Unpausing restarts the loop by calling `loop()` directly.
- **Rendering** redraws everything each frame (`draw`: grid, board, ghost at alpha 0.2, current piece). The next-piece preview (`drawNext`) is drawn only on spawn.
- **Restart** is just `init()`, which resets all state.

## Gotchas

- `COLS`, `ROWS`, and `BLOCK` must match the `<canvas id="board">` `width`/`height` in `index.html` (`COLS*BLOCK × ROWS*BLOCK`). The preview canvas assumes a 4×4 grid of 30px blocks (120×120).
- `endGame()` is reached from inside `loop()` (via `lockPiece` → `spawn`), and `loop()` schedules the next frame after that `cancelAnimationFrame`. So the rAF loop keeps running after game over (input is ignored because of the `gameOver` flag).
- `togglePause()` shows the overlay when pausing but never adds `hidden` back when resuming.
