# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A collection of browser-based games, each built as a single self-contained HTML file (HTML + CSS + JS, no build tools or dependencies).

## Running Games

Open any `.html` file directly in a browser — no server needed:
```
open tictactoe.html
open snakeladder.html
```

## Shared Visual Style

All games use the same design tokens — keep new games consistent:
- Background: `#1a1a2e` | Cell/card bg: `#16213e` | Hover: `#0f3460`
- Player 1 / primary accent: `#e94560` (red)
- Player 2 / secondary accent: `#a8dadc` (teal)
- Font: `'Segoe UI', sans-serif`; titles uppercase with `letter-spacing`
- Buttons: transparent with colored border, background fills on hover (two variants: primary red, secondary teal)

## Game Architectures

### tictactoe.html — 5×5, win = 4-in-a-row

**State machine:** `MENU → PLAYING` (PvP) or `MENU → DIFFICULTY_SELECT → PLAYING` (PvAI). Three `<div class="screen">` elements are shown/hidden via the `.active` class.

**Board:** flat `Array(25)`, index = `row * 5 + col`. `renderBoard()` builds the DOM fresh each game; `syncCells()` reconciles the array to the DOM.

**Win detection (`checkWinner`):** slides a window of 4 across all rows, columns, diagonals, and anti-diagonals. The inner loop breaks on an empty cell **or** a cell belonging to the other player — both conditions must be checked, otherwise a mixed sequence like `O O X O` falsely matches.

**AI levels:**
- Easy → `getRandomMove()` (random empty cell)
- Medium → `getMediumMove()`: win if possible → block opponent's win → random
- Hard → `getBestMoveMinimax()`: minimax with alpha-beta pruning, depth limit 6

AI moves fire via `setTimeout(..., 350)` after the player's move; clicks are ignored while `current === 'O'` in PvAI mode.

---

### snakeladder.html — standard 10×10 board

**Board numbering:** snake-pattern — row 0 (bottom) = squares 1–10 left-to-right, row 1 = 11–20 right-to-left, alternating. `squareToGrid(sq)` converts a square number to CSS `grid-row`/`grid-column`.

**Snakes** (slide down): 99→78, 95→75, 93→73, 87→24, 64→60, 62→19, 54→34, 17→7

**Ladders** (climb up): 4→14, 9→31, 20→38, 28→84, 40→59, 51→67, 63→81, 71→91

**Turn flow:** player clicks "Roll Dice" → random 1–6 → move piece → check snake/ladder → check win (reach exactly 100; overshoot = stay) → switch player. Snake/ladder teleport fires in a nested `setTimeout` to allow the first render to show before jumping.

## Adding a New Game

One `.html` file with inline `<style>` and `<script>`, using the shared color tokens above. No build step needed.
