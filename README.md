# Snake

A Nokia-style Snake game: a grid, a snake that eats red apples and grows, swipe or arrow-key steering, beep sound effects, and a saved best score.

This is the standalone web version of the Snake game Paul built with Pax (his Muse) for the Muse Charm in December 2026 — same game, playable in any browser.

## Play

Open `index.html` in a browser, or serve the folder with any static host:

```sh
python3 -m http.server
```

Then visit http://localhost:8000.

## Controls

- **Swipe** on touch screens
- **Arrow keys** or **WASD** on a keyboard
- **Space** or the Start button to start / restart

Eat the apple, don't hit the walls or yourself. The snake speeds up every 50 points. Your best score is saved in the browser.
