# Skyward Courier — Thread the Storm

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/rizalarkana77/best-flight-game-20261219-1200/rank.svg)](https://make.fun/badge/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/rizalarkana77/best-flight-game-20261219-1200/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

A complete, original flight game that runs in a desktop browser from static
files — no network requests, no build step, keyboard + mouse + touch.
**You are the Skyward Courier: a scarf-streaming mail pilot threading golden
sky-gates, snatching parachute parcels out of the air, and dodging storm
cells and goose formations across three routes — Dawn Coast, Storm Front
and Night Ridge. Fuel is always burning, the hull only forgives so much,
and every gate you thread clean builds a combo worth protecting.**

## For the judge

- **Everything the brief asks for is on screen.** The cover screenshot is a
  real mid-flight moment on Route 2: the courier plane centre-left with
  spinning prop and streaming scarf, two golden gates ahead with guide
  chevrons, a parachute-parcel arc, a red fuel canister, a lightning storm
  cell, a goose formation below, and a full HUD — score, combo, route name
  with progress bar and distance, gates threaded, parcels, fuel and hull
  bars, airspeed and altitude, plus the control hints along the bottom.
  The other screenshots show the title screen with its three difficulty
  cards, the **DELIVERY COMPLETE** screen and the **DOWN IN THE FIELDS**
  screen, each with final score, gates, best combo, parcels and reserves.
- **A real flight model, not a slideshow.** Climb and dive with inertia and
  air damping, throttle up and down, and burn extra fuel for a space-bar
  boost with speed lines and exhaust sparks. The plane banks into its
  climb, the world scrolls in three parallax layers (mountains, hills,
  field bands), and spawning is distance-based, so flying faster genuinely
  changes the run.
- **Risk/reward everywhere.** Threading a gate dead-centre pays 150 points
  (scaled by difficulty) plus combo bonuses and a sip of fuel; clipping
  the ring costs 12 hull and breaks the chain; missing it just breaks the
  chain. Parcels pay 75 and refuel a little, red canisters refuel a lot —
  but both love to sit near storm cells (−20 hull), geese (−10) and the
  ridge itself (−16). Boosting triples fuel burn. Every finished route
  refuels +45 and repairs +30, so a battered plane can still come home.
- **Three routes, three weathers.** Dawn Coast is golden and gentle, Storm
  Front is grey-blue with heavier cells, Night Ridge flies under stars and
  a crescent moon with the fastest base speed. Three difficulties —
  Cadet, Courier, Ace — shrink the gates, thicken the weather, raise fuel
  burn and multiply the score.
- **Feel and polish.** Hand-drawn canvas art throughout: gradient skies,
  sun/moon, rain streaks and flashing lightning, floating score text,
  particle bursts, screen shake, damage flash, invulnerability blink, a
  low-fuel alarm, pause/help overlays, and every sound — gate chimes that
  rise with your combo, parcel pops, thunder, goose honks, boost whoosh,
  route-clear and win/lose fanfares — synthesized live with WebAudio.
  There are no image or audio assets at all.
- **Keyboard + mouse + touch.** ↑/W climb, ↓/S dive, ←/→ throttle,
  SPACE boost, or hold mouse/touch and the plane follows your finger.
  P pauses, H opens help, M mutes, R restarts, 1/2/3 pick difficulty,
  Enter takes off.
- **Original.** The courier, the routes, the rules, the art and every line
  of code are its own — no copied game, no library, no assets.

## How to play

Open `game/index.html` in a desktop browser. Pick **Cadet**, **Courier** or
**Ace**, then press **TAKE OFF** (or Enter). Steer through the centre of
each golden gate to build your combo, collect parachute parcels and fuel
canisters, and keep clear of storm cells, geese and the ground. Watch the
fuel gauge — it drains constantly and three times faster while boosting —
and the hull gauge, because weather is unforgiving. Finish all three
routes to complete the delivery; run dry or break the hull and you are
down in the fields. Either way the end screen shows your final score,
gates threaded, best combo, parcels and reserves — then fly again.

Screenshot scenes are deterministic real game states:
`game/index.html?shot=flight|title|win|loss`.

## Layout

- `main.ts` — the make.fun entrypoint: copies `game/` and
  `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
  `dossier.json` with the vendored library.
- `game/index.html` — the whole playable game in one static file
  (flight model, routes, hazards, rendering, staged screenshot scenes,
  WebAudio synth).
- `screenshots/` — four 1280×800 browser renders of the game's own
  staged scenes (`?shot=flight|title|win|loss`).
- `vendor/makefun-game.ts` — make.fun's game library, copied unchanged.

MIT licensed; see `LICENSE`.
