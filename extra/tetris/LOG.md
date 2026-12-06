# Log

## Plan
Port my Java Tetris to the web so anyone can play it from a link, including on a phone. Keep the core game I already had (pieces, line clears, scoring, levels) and add things the Java version didn't have: hold, ghost piece, a next-piece preview, proper wall kicks, and touch controls.

## Changes
- **Dec 6, 2026:** Built the web version with Claude. It has the canvas board, 7-bag randomizer, SRS rotation and wall kicks, ghost piece, hold, 3-piece preview, levels, scoring, lock delay, high score, pause, and touch and swipe controls.
- **Dec 6, 2026:** Tested it in a headless browser by playing about 400 random key presses until game over, then checking pause and high score. Also set up a 4-line clear with a vertical I piece to check the scoring: 4 lines cleared and 832 points (800 for the Tetris plus 32 for the hard drop). No console errors.
- **Dec 6, 2026:** Restyled it as a handheld console with a 4-shade green LCD. With only 4 shades, color can't tell the pieces apart, so each piece gets its own pixel pattern (solid, hollow, dot, stripes, checker). Added an on-screen D-pad, A/B and Hold/Start buttons. Re-tested gameplay and the 4-line clear.
