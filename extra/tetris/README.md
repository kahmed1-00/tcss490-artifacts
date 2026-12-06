# Tetris (Web)

A browser version of the Tetris game I first wrote in Java. You can play it on a laptop or a phone.

**Play:** https://kahmed1-00.github.io/tcss490-artifacts/extra/tetris/

## Features
- All 7 pieces drawn from a shuffled "7-bag," so you never go too long without a line piece
- SRS rotation with wall kicks, so pieces rotate off walls and into tight spots like in modern Tetris
- Ghost piece, a hold slot, and a 3-piece Next preview
- Speed goes up every 10 lines. Scoring: 100 / 300 / 500 / 800 points for 1–4 lines (times the level), plus points for dropping
- Lock delay, so you can still slide a piece briefly after it lands
- High score saved in your browser
- Phone controls: on-screen buttons, plus swipes on the board (tap to rotate, swipe sideways to move, swipe down to drop, swipe up to hold)
- Pauses automatically when you switch tabs

## Controls (keyboard)
| Key | Action |
|---|---|
| ← → | Move |
| ↓ | Soft drop |
| Space | Hard drop |
| ↑ or X | Rotate right |
| Z | Rotate left |
| C or Shift | Hold |
| P or Esc | Pause |

## Run it
Open `index.html` in a browser. It's one file with no build step.

## Built with
HTML canvas and vanilla JavaScript. I ported it from my Java version with Claude as an extra artifact for TCSS 490 at UW Tacoma (Autumn 2026).
