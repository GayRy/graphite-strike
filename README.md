# GRAPHITE STRIKE

A browser FPS where the players **are** the symbols: blue **○ Circle** vs red
**✕ Cross**, fighting with mechanical pencils over a Tic-Tac-Toe board.

Capture the 9 points, connect three in a line, win the match. 5v5 with bots
filling empty slots, or open an online room and play with friends.

**Designed by Gary Hung, built with AI assistance (Muse).** Every design
decision below — the characters, weapons, maps and rules — came from Gary;
the code was written iteratively with an AI pair-programmer, playtested by
Gary on his own machine, and fixed version by version from his feedback.

## How to play

- **GitHub Pages:** enable Pages for this repo (Settings → Pages → deploy
  from `main`, root) and open the published URL.
- **Locally:** download `index.html` and open it in Chrome or Edge. It is a
  single self-contained file — no install, no server.
- Click to lock the mouse (true pointer lock, CS-style free look), `Esc` to
  pause. Best on desktop; mobile touch controls are included.

## The concept (Gary's design)

- **Literal ○ / ✕ characters** — no humans. Thick blue rings and red crosses
  with tiny arms, holding mechanical pencils.
- **Tic-Tac-Toe capture board** — 9 points, all neutral at the start;
  capture points and connect three in a line to win, while defending yours.
- **Stationery weapons** — mechanical pencils firing graphite lead:
  **2B = 5.53mm** (fast) and **4B = 7.76mm** (heavy), plus fountain pen,
  marker, stapler, rainbow-ink minigun and a $9,999 homing rocket.
- **Pen & eraser utilities** — pen speeds up your team's capture, eraser
  slows the enemy's. Correction-fluid grenade and compass dash too.
- **Mounts** — Circle rides a correction-tape dispenser, Cross rides a
  correction pen, based on Gary's reference photos.
- Spawn speed boost until you near a point, square spawn rooms with
  immunity, +50 health packs, white correction-fluid death effect.

## Features (V12.1)

- 5v5 matches, bots fill empty slots; exactly 5 per team
- Permanent gun unlocks + menu loadout (buy once, keep forever); pistol
  always owned; in-game money from kills, assists, captures and wins
- 5 maps (PAPER, CHRISTMAS, DESK, 1920s night street, daytime board),
  enclosed and symmetrical, with traps, speed pickups and spring pads
- Utilities unlocked by buying or levelling up (XP / level system)
- Hat & moustache gacha (Common 60% / Rare 25% / Mythic 11% / Legendary 4%)
- **Online rooms** with room codes (PeerJS / WebRTC), host-authoritative,
  bots fill to 5v5 — everyone needs the same version
- **CHALLENGE KZ climb courses** — 3 long ascending courses (Cyberpunk /
  8-Bit / Mario-style), 65 platforms and 63 jumps each, 14 checkpoints,
  target-shoot gates, medals and per-map leaderboards. Every course was
  bot-verified end-to-end through the real physics before release.
- **TUTORIAL** — 13 guided steps: goal, movement, aiming, items, unlocking
  guns, and the minigun/rocket end-game weapons
- Three visual styles: Default, Cyberpunk (neon-noir), 8-Bit
- Procedural music and sound effects, kill-streak announcements
- Diagnostics: `F8` tracer test, `F9` diagnostic line, `Tab` scoreboard

## Controls

| Input | Action |
| --- | --- |
| WASD + mouse | Move / look (pointer lock) |
| LMB / RMB | Shoot / aim down sights |
| 1 / 2 | Pistol / primary weapon |
| Q / E / F / C | Pen boost / eraser slow / fluid grenade / dash |
| Shift or X | Crouch |
| V | Sprint |
| Tab | Scoreboard |
| Esc / P | Pause / options |

## Tech

- **Rust** game core compiled to **WebAssembly**, with a JavaScript shell —
  chosen for performance, targeting a stable 60 FPS first
- Fixed-timestep simulation, pooled effects, adaptive resolution and
  quality presets, FPS readout
- Single-file build: the whole game ships as one `index.html`
- PeerJS (WebRTC) for online rooms; `localStorage` for saves, unlocks and
  leaderboards

## Development journey

Built in the open, one playtest at a time (full detail in
[CHANGELOG.md](CHANGELOG.md)):

- **V1–V2** — Rust/WASM core, 5v5 bots, Tic-Tac-Toe capture; characters
  rebuilt as literal ○/✕ after Gary's feedback, concept art approved first
- **V3–V7** — enclosed symmetrical maps, LMB/RMB ADS, spawn rooms, and the
  pointer-lock saga: only true CS-style pointer lock was acceptable, no
  edge-turn substitutes; local file play confirmed working
- **V8–V10** — music/SFX, kill streaks, skins, permanent gun unlocks,
  rainbow minigun, homing rocket, online rooms, Christmas/Desk maps, gacha
- **V11–V12** — staged reload animations, muzzle-origin tracers (root cause
  was a mirrored camera up-vector), KZ challenge courses rebuilt longer and
  bot-verified, Cyberpunk neon-noir style
- **V12.1** — deep audit (~230 automated assertions): fixed a wall-blocked
  challenge target, ADS gun height, Cyberpunk hang on weak GPUs, and made
  mesh building ~2.5x faster

## Honest status

- Single-player vs bots is playtested and working.
- Online rooms are implemented but **not yet verified on two real
  machines** — treat them as experimental.
- Pointer lock needs a top-level page (local file or GitHub Pages); some
  embedded iframes block it.
- The Cyberpunk style is a stylised neon-noir approximation within a web
  engine, not AAA photorealism.
