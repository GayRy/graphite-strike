# GRAPHITE STRIKE — Changelog

## V12.1 — 2026-12-25 (deep audit + perfect pass)
Full re-verification of V12 with a headless harness driving the real
WASM core (input bits + mouse only, ~230 assertions): all 8 guns hip+ADS
muzzle NDC, reload stages/timing, semi/auto/burst, damage/headshot,
rocket homing + lock, cant-shoot regressions (restart/crouch/pause/spawn),
movement speeds/jump/crouch/dash, spawn doors on all 5 maps, health pack,
5v5 + bot capture on all maps, full-match win/timer, utilities, KZ bot
full-clear x3, gate-target shooting from platform centre, tutorial
in-world completion, gacha rates (40k rolls), leaderboard/snapshot/
profile sanitising, 10-minute stability sim (no NaN vertices).
Bugs found and fixed:
- CHALLENGE gate 0 side target was wall-blocked from the platform centre
  on 8-BIT and MARIO-style (smaller gap scale) — shots ate the gate wall.
  Side targets pushed further out and raised; harness now shoots every
  target of every gate from the platform centre (27/27). KZ bot re-cleared
  all 3 courses (Cyberpunk 83.6s / 8-Bit 75.7s / Mario 77.9s at careful
  per-jump bot pace, 2-3 falls with retries).
- ADS gun sat too low (muzzle tip NDC y ~-0.45, near the bottom quarter).
  ADS now raises the gun toward the crosshair (tip ~-0.25, body top still
  clear of centre); tracer still leaves from the exact muzzle tip.
- Performance: mesh building cost ~10-12ms/frame (match) in audit.
  Optimised vertex fast path, single-normal quads and trig caches in
  cylinder/sphere/torus builders — now ~4.5ms match / ~1.5ms challenge /
  ~4.6ms menu, identical visuals and vertex counts.
- Cyberpunk style no longer permanently overwrites your saved quality
  setting to High (which also disabled shadow step-down). Cyberpunk+Auto
  still renders at High caps; adaptive resolution now reacts in 600ms
  (was 1.6s) with a bigger first cut and shadow step-down on any quality,
  so weak GPUs reach a smooth frame rate in ~2s instead of ~13s.
- Version bumped to V12.1 everywhere including online rooms (V12 and
  V12.1 cannot join each other). Saves, guns, skins and the V12
  leaderboard carry over unchanged.
Still needs Gary's machine to confirm: real-GPU Cyberpunk frame rate,
pointer-lock feel, online two-machine room, tracer origin screenshot (F8).

## V12 — 2026-12-24
- TRACER ROOT-CAUSE FIX (second failure, properly diagnosed): the camera
  basis up-vector was inverted, so the V11 muzzle offset was mirrored ABOVE
  the crosshair in world space — that is why tracers never read as coming
  from the gun. Fixed the basis, and the tracer origin is now the exact
  rendered viewmodel muzzle tip (same frame maths as the gun model,
  projected to screen, placed on the identical ray in world space):
  hip-fire starts lower-right (measured NDC 0.186,-0.378 = 59% across,
  69% down), ADS starts low-centre (0,-0.47), converging to the crosshair
  hit point. All guns incl. minigun ink; rocket now launches from the tube
  mouth and converges. Tracer life/brightness raised so the origin is
  actually visible, still thin/short/fading with no centre blocking.
- New TRACER TEST (F8 or Settings): slow 1.4s trail, gold ring + dot on the
  muzzle tip, gold origin marker — screenshot it mid-shot to verify.
  F9 debug line now shows muzzle NDC + tracer-test state.
- CHALLENGE maps rebuilt as CS KZ-style climb courses (kz_beginner /
  golden-KZ inspired): all 3 maps are now 65 platforms / 63 jumps / 14
  checkpoints / 3 target gates, ascending in staged sections (basic →
  long jumps → bhop → beams → stairs → dash gap → crouch tunnel → moving
  platforms → spring → precision → final long jump). KZ speedometer HUD
  (u/s + m/s + jump count + AIR indicator), T = checkpoint respawn +3s,
  fall = checkpoint +3s, R = restart, coins −0.3s kept.
- Completability bot-verified BEFORE shipping: a scripted NPC drove the
  real physics (input bits + mouse only) through every map end-to-end with
  0 falls — Cyberpunk 60.4s, 8-Bit 63.9s, Mario-style 64.4s (bot pace;
  first human clear roughly 2-4 min). Hardest required jump is the dash
  gap at 80% of proven max capability; longest normal jump 72%. The old
  Mario course could be impossible; the new one is the widest/easiest and
  bot-cleared. Medals recalibrated above bot pace (Cyberpunk gold 1:20,
  8-Bit/Mario gold 1:25). Leaderboard RESET for the new courses (noted in
  the challenge screen).
- CYBERPUNK style redone toward Cyberpunk 2077, away from cartoon:
  de-saturated material tones with procedural panel seams/grime, wet
  up-facing surfaces with pink/cyan/yellow neon reflections and puddle
  sheen, side neon fills, emissive bloom core, height fog (blue low,
  magenta high), filmic S-curve grade, teal shadows / warm highlights,
  vignette, lens dirt + grain; denser city (34 towers, glass strips,
  neon signage, cables, rain streaks, wet platform slabs). UI switched to
  signal-yellow angular clipped panels with scanlines. Cyberpunk defaults
  to the sharpest image + full shadows with adaptive resolution to hold
  60 FPS and an honest in-game note when the device drops detail. Honest
  limit: this is a stylised web-engine approximation, not CP2077 photoreal.
- Security: online player names are now escaped/sanitised before rendering
  (killfeed, scoreboard, leaderboard) — a malicious room guest can no
  longer inject markup through their name.
- Online rooms now check for V12 (everyone needs the same version).

## V12 — 2026-12-24
- TRACER ROOT-CAUSE FIX (second failure, properly diagnosed): the camera
  basis up-vector was inverted, so the V11 muzzle offset was mirrored ABOVE
  the crosshair in world space — that is why tracers never read as coming
  from the gun. Fixed the basis, and the tracer origin is now the exact
  rendered viewmodel muzzle tip (same frame maths as the gun model,
  projected to screen, placed on the identical ray in world space):
  hip-fire starts lower-right (measured NDC 0.186,-0.378 = 59% across,
  69% down), ADS starts low-centre (0,-0.47), converging to the crosshair
  hit point. All guns incl. minigun ink; rocket now launches from the tube
  mouth and converges. Tracer life/brightness raised so the origin is
  actually visible, still thin/short/fading with no centre blocking.
- New TRACER TEST (F8 or Settings): slow 1.4s trail, gold ring + dot on the
  muzzle tip, gold origin marker — screenshot it mid-shot to verify.
  F9 debug line now shows muzzle NDC + tracer-test state.
- CHALLENGE maps rebuilt as CS KZ-style climb courses (kz_beginner /
  golden-KZ inspired): all 3 maps are now 65 platforms / 63 jumps / 14
  checkpoints / 3 target gates, ascending in staged sections (basic →
  long jumps → bhop → beams → stairs → dash gap → crouch tunnel → moving
  platforms → spring → precision → final long jump). KZ speedometer HUD
  (u/s + m/s + jump count + AIR indicator), T = checkpoint respawn +3s,
  fall = checkpoint +3s, R = restart, coins −0.3s kept.
- Completability bot-verified BEFORE shipping: a scripted NPC drove the
  real physics (input bits + mouse only) through every map end-to-end with
  0 falls — Cyberpunk 60.4s, 8-Bit 63.9s, Mario-style 64.4s (bot pace;
  first human clear roughly 2-4 min). Hardest required jump is the dash
  gap at 80% of proven max capability; longest normal jump 72%. The old
  Mario course could be impossible; the new one is the widest/easiest and
  bot-cleared. Medals recalibrated above bot pace (Cyberpunk gold 1:20,
  8-Bit/Mario gold 1:25). Leaderboard RESET for the new courses (noted in
  the challenge screen).
- CYBERPUNK style redone toward Cyberpunk 2077, away from cartoon:
  de-saturated material tones with procedural panel seams/grime, wet
  up-facing surfaces with pink/cyan/yellow neon reflections and puddle
  sheen, side neon fills, emissive bloom core, height fog (blue low,
  magenta high), filmic S-curve grade, teal shadows / warm highlights,
  vignette, lens dirt + grain; denser city (34 towers, glass strips,
  neon signage, cables, rain streaks, wet platform slabs). UI switched to
  signal-yellow angular clipped panels with scanlines. Cyberpunk defaults
  to the sharpest image + full shadows with adaptive resolution to hold
  60 FPS and an honest in-game note when the device drops detail. Honest
  limit: this is a stylised web-engine approximation, not CP2077 photoreal.
- Security: online player names are now escaped/sanitised before rendering
  (killfeed, scoreboard, leaderboard) — a malicious room guest can no
  longer inject markup through their name.
- Online rooms now check for V12 (everyone needs the same version).

## V12 — 2026-12-24
- TRACER ROOT-CAUSE FIX (second failure, properly diagnosed): the camera
  basis up-vector was inverted, so the V11 muzzle offset was mirrored ABOVE
  the crosshair in world space — that is why tracers never read as coming
  from the gun. Fixed the basis, and the tracer origin is now the exact
  rendered viewmodel muzzle tip (same frame maths as the gun model,
  projected to screen, placed on the identical ray in world space):
  hip-fire starts lower-right (measured NDC 0.186,-0.378 = 59% across,
  69% down), ADS starts low-centre (0,-0.47), converging to the crosshair
  hit point. All guns incl. minigun ink; rocket now launches from the tube
  mouth and converges. Tracer life/brightness raised so the origin is
  actually visible, still thin/short/fading with no centre blocking.
- New TRACER TEST (F8 or Settings): slow 1.4s trail, gold ring + dot on the
  muzzle tip, gold origin marker — screenshot it mid-shot to verify.
  F9 debug line now shows muzzle NDC + tracer-test state.
- CHALLENGE maps rebuilt as CS KZ-style climb courses (kz_beginner /
  golden-KZ inspired): all 3 maps are now 65 platforms / 63 jumps / 14
  checkpoints / 3 target gates, ascending in staged sections (basic →
  long jumps → bhop → beams → stairs → dash gap → crouch tunnel → moving
  platforms → spring → precision → final long jump). KZ speedometer HUD
  (u/s + m/s + jump count + AIR indicator), T = checkpoint respawn +3s,
  fall = checkpoint +3s, R = restart, coins −0.3s kept.
- Completability bot-verified BEFORE shipping: a scripted NPC drove the
  real physics (input bits + mouse only) through every map end-to-end with
  0 falls — Cyberpunk 60.4s, 8-Bit 63.9s, Mario-style 64.4s (bot pace;
  first human clear roughly 2-4 min). Hardest required jump is the dash
  gap at 80% of proven max capability; longest normal jump 72%. The old
  Mario course could be impossible; the new one is the widest/easiest and
  bot-cleared. Medals recalibrated above bot pace (Cyberpunk gold 1:20,
  8-Bit/Mario gold 1:25). Leaderboard RESET for the new courses (noted in
  the challenge screen).
- CYBERPUNK style redone toward Cyberpunk 2077, away from cartoon:
  de-saturated material tones with procedural panel seams/grime, wet
  up-facing surfaces with pink/cyan/yellow neon reflections and puddle
  sheen, side neon fills, emissive bloom core, height fog (blue low,
  magenta high), filmic S-curve grade, teal shadows / warm highlights,
  vignette, lens dirt + grain; denser city (34 towers, glass strips,
  neon signage, cables, rain streaks, wet platform slabs). UI switched to
  signal-yellow angular clipped panels with scanlines. Cyberpunk defaults
  to the sharpest image + full shadows with adaptive resolution to hold
  60 FPS and an honest in-game note when the device drops detail. Honest
  limit: this is a stylised web-engine approximation, not CP2077 photoreal.
- Security: online player names are now escaped/sanitised before rendering
  (killfeed, scoreboard, leaderboard) — a malicious room guest can no
  longer inject markup through their name.
- Online rooms now check for V12 (everyone needs the same version).

## V12 — 2026-12-24
- TRACER ROOT-CAUSE FIX (second failure, properly diagnosed): the camera
  basis up-vector was inverted, so the V11 muzzle offset was mirrored ABOVE
  the crosshair in world space — that is why tracers never read as coming
  from the gun. Fixed the basis, and the tracer origin is now the exact
  rendered viewmodel muzzle tip (same frame maths as the gun model,
  projected to screen, placed on the identical ray in world space):
  hip-fire starts lower-right (measured NDC 0.186,-0.378 = 59% across,
  69% down), ADS starts low-centre (0,-0.47), converging to the crosshair
  hit point. All guns incl. minigun ink; rocket now launches from the tube
  mouth and converges. Tracer life/brightness raised so the origin is
  actually visible, still thin/short/fading with no centre blocking.
- New TRACER TEST (F8 or Settings): slow 1.4s trail, gold ring + dot on the
  muzzle tip, gold origin marker — screenshot it mid-shot to verify.
  F9 debug line now shows muzzle NDC + tracer-test state.
- CHALLENGE maps rebuilt as CS KZ-style climb courses (kz_beginner /
  golden-KZ inspired): all 3 maps are now 65 platforms / 63 jumps / 14
  checkpoints / 3 target gates, ascending in staged sections (basic →
  long jumps → bhop → beams → stairs → dash gap → crouch tunnel → moving
  platforms → spring → precision → final long jump). KZ speedometer HUD
  (u/s + m/s + jump count + AIR indicator), T = checkpoint respawn +3s,
  fall = checkpoint +3s, R = restart, coins −0.3s kept.
- Completability bot-verified BEFORE shipping: a scripted NPC drove the
  real physics (input bits + mouse only) through every map end-to-end with
  0 falls — Cyberpunk 60.4s, 8-Bit 63.9s, Mario-style 64.4s (bot pace;
  first human clear roughly 2-4 min). Hardest required jump is the dash
  gap at 80% of proven max capability; longest normal jump 72%. The old
  Mario course could be impossible; the new one is the widest/easiest and
  bot-cleared. Medals recalibrated above bot pace (Cyberpunk gold 1:20,
  8-Bit/Mario gold 1:25). Leaderboard RESET for the new courses (noted in
  the challenge screen).
- CYBERPUNK style redone toward Cyberpunk 2077, away from cartoon:
  de-saturated material tones with procedural panel seams/grime, wet
  up-facing surfaces with pink/cyan/yellow neon reflections and puddle
  sheen, side neon fills, emissive bloom core, height fog (blue low,
  magenta high), filmic S-curve grade, teal shadows / warm highlights,
  vignette, lens dirt + grain; denser city (34 towers, glass strips,
  neon signage, cables, rain streaks, wet platform slabs). UI switched to
  signal-yellow angular clipped panels with scanlines. Cyberpunk defaults
  to the sharpest image + full shadows with adaptive resolution to hold
  60 FPS and an honest in-game note when the device drops detail. Honest
  limit: this is a stylised web-engine approximation, not CP2077 photoreal.
- Security: online player names are now escaped/sanitised before rendering
  (killfeed, scoreboard, leaderboard) — a malicious room guest can no
  longer inject markup through their name.
- Online rooms now check for V12 (everyone needs the same version).

## V11 — 2026-12-24
- Shooting visuals root-cause fix: tracers now originate from the gun muzzle
  (lower-right, converging to the crosshair) instead of the player's head;
  thin segmented fade, 0.055s life — no more thick laser across centre screen
- Backfire/recoil/smoke minimised: viewmodel kicks back + down-right, tiny
  side-vent puff below the gun line, fast fade; ADS view completely clear
- Reload animation redesigned per gun type: tilt → eject lead tube / magazine
  / ink tank / spent casing → insert new one → rack, with staged sounds and
  HUD stage label (EJECT / LOAD / RACK)
- New CHALLENGE speedrun mode: CYBERPUNK neon rooftops, 8-BIT pixel world and
  MARIO-style platform courses; parkour + dash gaps + springs + crouch tunnels
  + shoot-targets-to-open-gates, checkpoints, fall = respawn +3s, coins −0.3s,
  timer HUD, finish screen (time / accuracy / score / medal), per-map
  leaderboard top 10 with name entry, R = instant restart
- New TUTORIAL: 13 step-by-step lessons in a training hall (goal, movement,
  aiming, items, money/store/loadout, gun unlocks with MINIGUN and ROCKET
  explicitly marked END-GAME guns), skippable, one-time +$300 / +50 XP reward
- Graphics style option (menu + Settings, persisted): DEFAULT (current look),
  CYBERPUNK AAA cinematic (neon rim light, emissive glow, filmic grade,
  vignette, full shadows, sharp image) and 8-BIT (chunky pixel rendering,
  limited palette, retro UI); quality presets + adaptive resolution kept,
  FPS warning shown if CYBERPUNK AAA is too heavy for the device
- Online rooms now check for V11 (everyone in the room needs the same version)

## V10 — 2026-12-23
- Fixed end-of-match MENU button (it had no click listener); match end releases pointer lock
- Guns are now one-time permanent purchases; choose your gun in the menu LOADOUT
- Minigun redesigned: rainbow-ink barrels, coloured ink tracers and splats
- Rocket is now a $9,999 OP homing weapon with lock-on warning (break line of sight to shake it)
- All weapon recoil/smoke redesigned smaller, side-venting and translucent — no longer blocks your view
- Online multiplayer rooms (room code, host-authoritative, bots fill to 5v5)
- All 9 capture points start neutral
- New CHRISTMAS and DESK maps; more walls, ink traps, speed-boost pickups, spring pads, falling-eraser hazards on all maps
- Utilities (pen / eraser / fluid / dash) unlock via store purchase or levelling up; XP/LEVEL system added
- Hat & moustache gacha in the store: COMMON 60% / RARE 25% / MYTHIC 11% / LEGENDARY 4%, duplicates refunded
- Discord / GitHub buttons bottom-right of the menu (links set in Settings)

## V9 — 2026-12-23
- Fixed can't-shoot after restart/new match (stale last-shot timer); all fire gates self-heal, blocked shots show the reason, F9 diagnostic line
- Hold-Tab scoreboard (K/D/A, captures, money)
- Pistol start, one primary gun per match bought in-game
- Added minigun (100 rounds, spin-up) and rocket (splash)

## V8 / V8.1 — 2026-12-23
- Crouch default Shift; full bug audit (○/✕ disappearing while shooting fixed)
- Original music (title + in-game, ducks on death) and kill-streak sounds; exactly 5v5
- Clean UI, bigger detailed pen gun with recoil, skins store (player + pen skins bought with earned money)
- New larger PAPER MAP (graph-paper style)

## V7 — 2026-12-23
- CS 1.6-style true pointer lock only (no continuous turning); dead lock-button fixed
- Standalone HTML export route for local play

## V1–V6 — 2026-12-22
- Core game: ○ vs ✕, Tic-Tac-Toe capture board, mechanical-pencil weapons (2B 5.53mm / 4B 7.76mm), pen/eraser utilities, mounts, spawn speed boost
- Literal ○/✕ characters, concept-style map, night street map, white death effects
- Mouse look / ADS / +50 health packs / crouch / spawn rooms / item guide / Esc pause & settings
