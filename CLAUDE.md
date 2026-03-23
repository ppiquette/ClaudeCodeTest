# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Browser-based games built as single self-contained HTML files. No build tools, no dependencies, no server required — open any `.html` file directly in a browser.

## Running the Games

```bash
# Windows — open in default browser
powershell.exe -Command "Invoke-Item 'shooter.html'"
powershell.exe -Command "Invoke-Item 'tictactoe.html'"
```

## Git & GitHub Workflow

All changes must be committed with clean messages and pushed to GitHub after every meaningful change.

- Remote: `https://github.com/ppiquette/ClaudeCodeTest`
- Branch: `master`

```bash
git add <file>
git commit -m "descriptive message"
git push
```

## Architecture

Each game is a single HTML file with inline CSS and JavaScript — no external assets, no frameworks.

### `shooter.html` — Top-Down Shooter
- **Game loop**: `requestAnimationFrame` calls `update()` then `draw()` each frame
- **State machine**: `state` variable controls flow — `menu | playing | levelComplete | gameOver`
- **Entities**: plain JS objects — `player`, `enemies[]`, `bullets[]`, `particles[]`
- **Spawning**: `waveQueue[]` holds enemy type strings; `spawnQueue` counts remaining; enemies trickle in via `spawnTimer`
- **Rendering**: all sprites drawn with Canvas 2D primitives (no image assets) — pixel-art style using filled rects/arcs
- **Controls**: `keys{}` object tracks keyboard state; `mouse` object tracks position and button state
- **Collision**: circle-vs-circle using `dist(a, b) < a.r + b.r`
- **Levels**: `buildWave(lvl)` generates enemy type arrays; difficulty scales by increasing count and adding Rusher/Tank types

### `tictactoe.html` — Tic Tac Toe
- Simple DOM-based; no canvas
- `board[]` array of 9 cells tracks state; `WINS[]` constant defines all winning lines
- Score persists across games within the session via `scores` object
