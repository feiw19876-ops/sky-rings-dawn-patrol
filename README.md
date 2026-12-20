# Sky Rings — Dawn Patrol

An original chase-view flight game in a single self-contained HTML file
(`game/index.html`, no network requests, no external assets).

Fly through all 14 glowing rings before time runs out, over snow-capped
mountains and green fields, with a lit instrument HUD (altitude, speed,
heading, throttle), WebAudio engine and chime sounds, three levels with
rising wind, stall warnings, pause and restart.

Controls: mouse or Arrow keys / WASD to steer, Shift / Ctrl for throttle,
P pause, R restart. Touch steering supported.

Run: open `game/index.html` in a desktop browser, or `node serve.ts`.
Entry program: `node main.ts` (Node 22+) copies `game/` and
`screenshots/` to `/output` and writes `dossier.json`.

MIT licensed.
