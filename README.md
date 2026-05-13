# Checkers

A single-file browser implementation of American checkers with three AI difficulty levels.

**[Play it](checkers.html)** — open `checkers.html` in any browser. No server or dependencies required.

---

## How to Play

- You play as **gold** (bottom). The CPU plays as **red** (top).
- Click a piece to select it, then click a highlighted square to move.
- If a capture is available, you must take it.
- Chain multiple captures in one turn when possible.
- Reach the opponent's back row to become a **King** (moves in any diagonal direction).
- Win by capturing all enemy pieces or leaving them with no legal moves.

For full rules: [Wikipedia — Draughts](https://en.wikipedia.org/wiki/Draughts)

---

## Difficulty

| Level  | Strategy |
|--------|----------|
| Easy   | Random move |
| Medium | Minimax search, depth 4 |
| Hard   | Minimax with alpha-beta pruning, depth 8 |

---

## Technical Overview

Everything lives in one self-contained `checkers.html` file — no frameworks, no build step, no external assets.

**Game logic** — The board is an 8×8 array of piece objects. Move generation enforces forced jumps and multi-jump chains. King promotion mid-jump ends the turn, matching standard American rules.

**AI** — Medium and Hard use [minimax](https://en.wikipedia.org/wiki/Minimax) with a heuristic that scores piece count, king value, center control, and back-row defense. Hard adds [alpha-beta pruning](https://en.wikipedia.org/wiki/Alpha%E2%80%93beta_pruning) to search deeper in the same time, plus a 15% chance to pick the second-best move to avoid predictable play.

**Rendering** — The board DOM is rebuilt from state on every turn. CSS `transform: translate()` animates piece movement; a click during animation drops transition durations to 20 ms to skip ahead.

**Sound** — All audio is synthesized at runtime using the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API). No audio files are loaded.

**Persistence** — Win/loss record is saved to `localStorage` and survives page refreshes.
