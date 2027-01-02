# CLAUDE.md — Virus Maze

## What this is
A 3D maze chase in one `index.html` (about 190 KB). No build step and no libraries: its own small WebGL2 renderer, the Google Font "Fredoka", Web Audio, and the device's voice (English). Touch, mouse and keyboard; no webcam.
A little plug robot runs through a giant glossy keyboard while slime floods in behind him. He pushes batteries, turns mirrors, uses portals, opens surprise powers, and tricks King Virus onto zap pads.

## How the file is laid out
Six `<script>` blocks, in this order (later blocks use `const`s from earlier ones). Search for the banner, not a line number.
| Banner | What is in it |
|---|---|
| `1. ENGINE` | maths, shaders, shapes, shadows, bloom, camera |
| `2. ART` | `WORLDS` (colours per level), materials, robot, viruses, King, machines, keycaps |
| `3. LEVELS` | `CFG`, `DIFF`, `PLANS` (the four mazes) |
| `4. GAME` | rules: moving, goo, viruses, surprises, machines, boss, autopilot |
| `5. SCENES` | camera and drawing for the title and the level |
| `6. SOUND` and `7. SCREENS, BUTTONS AND INPUT` | sounds, music, menu, HUD, input, main loop |

## Keep these (the designers asked for them)
- It must not feel easy, boring or cheap. That was the feedback on the first two sketches.
- The world is a glossy toy keyboard, and the menu is a keyboard too (PLAY is the space bar).
- The robot, the viruses and King Virus are our own characters. Do not turn them into characters from a TV show.
- One finger plays everything: hold and slide, or tap a spot. Space or a tap opens the surprise.
- The goo waits for the first move. Losing is short: restart at the last opened door, with King progress kept.
- A battery only rolls toward its socket, so nobody can get stuck.
- No family names in the code.

## Tuning
- `CFG`: robot speed, hearts, chips for a surprise (`need`), how far the finger may lead (`reach`), how long each power lasts.
- `DIFF`: per level: `goo`, `virus` and `hunt` speed (cells per second), `sight`, and the King: `zaps`, `forms`, `aim` / `jump` / `rest` seconds, `hops` in a row, `pads` lit at once.
- `PLANS`: the mazes. They use fixed seeds, so each level is the same every time. Change a seed for a new maze, then run the self-test.
- `WORLDS`: colours, light and slime for each level.

## Test
Open `index.html` and run this in the console (or with `agent-browser eval`). The autopilot plays all four levels without drawing them. Every level must say `win`; run it a few times, because viruses and surprises are random.
```js
(() => { VM.hold(1); VM.auto(1); const out = ['easy', 'medium', 'hard', 'impossible'].map(id => { VM.play(id); const G = VM.S.G; for (let n = 0; n < 24000 && G.phase !== 'win'; n++) { VM.fast(1); if (VM.S.screen === 'end' && G.phase === 'lose') document.getElementById('eGo').click(); } return id + ': ' + G.phase + ' in ' + Math.round(G.clock) + ' s'; }); VM.auto(0); VM.menu(); VM.hold(0); return out.join(', '); })()
```
Other console helpers: `VM.play('hard')`, `VM.auto(1)` to watch the autopilot, `VM.S.G` for the live state.

## Not tested yet
- A real iPad or Safari, the real frame rate, and how the sound and voice feel. Only Chrome has been tested.
- If frames take longer than 21 ms, the game lowers its own resolution (`RT.q`).
- Difficulty numbers are first guesses; adjust them after a real playtest.

## Code style
- `const` over `let`; early returns instead of nested `if`.
- Keep it a single file with no build step.
