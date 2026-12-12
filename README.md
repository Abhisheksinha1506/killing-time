# Killing Time — Tribute

![Concept art: Ghosts drift through a moonlit mansion foyer as an explorer reaches for a glowing Egyptian artifact.](docs/concept-art.svg)

A top-down haunted-estate crawler inspired by **Killing Time (USA)
(Beta)** — the unreleased PlayStation prototype SLUS-003.90, dumped
1997-04-28. It is the canceled LJN/3DO port of Studio 3DO's 1996
first-person horror shooter: a Long Island mansion bound by a 1930s
occult ritual, where the player hunts keys, weapons, and Egyptian
artifacts while fighting the dead. This tribute rebuilds that
fiction as a playable HTML5 game — because the disc itself cannot
be inspected without emulation, the gameplay is an original
implementation in the recovered setting's spirit.

## Overview

You wake in the mansion's foyer. Somewhere in the dark between the
library, the dining room, the portrait gallery, the master bedroom,
and the cellar lie **four Egyptian artifacts** — the things that
keep the ritual bound. Two of the doors are locked: one needs the
brass key, one the silver. The silver key itself waits inside the
cellar, behind the silver door — meaning you must find another way
in, or the silver key is a reward for pressing deeper first.

Four ghosts haunt the wings. They drift through their rooms until
you stray within their sight (~190 px with clear line-of-sight),
then they come for you — fast, cold, and hits hard. Your only
weapons are what the house gives you: a pistol in the foyer, loose
shells, bandages, and a blade that never needs reloading.

Collect all four artifacts and the front door — sealed until now —
will let you leave. Fail to, and the house keeps you.

## Features

- **A real mansion to explore** — 7 named rooms in a 34×25-tile
  grid with single-thick walls, 9 doorways, and three kinds of
  passage: open, key-locked (consumed on use), and artifact-sealed
- **Key & artifact economy** — brass and silver keys gate the upper
  and lower wings; 4 artifacts (Gallery, Master, Cellar, Hall) gate
  the exit; every pickup is placed to force route planning
- **Ghost AI with memory-lite states** — wander within their wing,
  aggro on LOS within ~190 px, chase at ~95 px/s, lose interest
  beyond ~300 px; 30 HP, die to pistol or melee
- **Two-weapon combat** — pistol (6-round mag, shells, R reload,
  280 px range) plus an infinite-use melee blade (short range,
  no ammo) for when the mag runs dry in a dark hallway
- **PS1-adjacent presentation** — near-black palette, dark floor
 boards, vignette edges, wisp-form ghosts with red eyes, floating
  pickup icons
- **Headless-testable sim** — all rules in `sim.js`; 24-check
  smoke suite runs under Node with no DOM

## How to Play / Controls

- **WASD or arrow keys** — move
- **Mouse** — aim (the figure turns to face the cursor)
- **Click / hold LMB** — fire the pistol (once you find it in the
  foyer)
- **SPACE or J** — melee attack in your facing direction
- **R** — reload the pistol
- **ENTER** — start, restart after death or victory

Locked doors open automatically when you touch them while carrying
the right key — the key is consumed. The front door (top of the
foyer) only opens with all 4 artifacts. Ghosts damage on contact
(14 HP) and knock you back; medkits restore 40 HP on pickup.

Route suggestion: the foyer pistol is right where you spawn — grab
it first. The hall connects everything; check the north hall for
the fourth artifact before descending.

## Getting Started / Run

No build step, no dependencies.

```sh
open game/index.html            # macOS
# or
python3 -m http.server 8000     # then http://localhost:8000/game/
```

## Verification

```sh
node game/tests/smoke.js        # 24 headless sim checks
node --check game/js/*.js       # syntax lint
```

The suite verifies map integrity (row widths, every item/ghost spawn
on a walkable tile), movement and wall collision, pistol pickup,
firing/reload economy, melee damage, ghost contact damage and death,
locked-door block/unlock/pass-through, the artifact-gated exit in
both states, bullet-vs-wall, bullet-kill, and artifact pickup.

## Game Content

- **Rooms**: Foyer, Library, Dining Room, North Hall, Portrait
  Gallery, Master Bedroom, Cellar — each with its own floor tint
- **Doors**: 6 open, brass-locked (hall→master), silver-locked
  (hall→cellar), exit-sealed (foyer front door)
- **Pickups**: 2 keys, 4 artifacts, 1 pistol, 3 shell boxes (+6
  each), 3 medkits (+40 HP)
- **Ghosts**: 4, one per wing — 30 HP, 14 damage, ~190 px detection,
  ~95 px/s chase
- **Player**: 100 HP, ~130 px/s, melee 34 dmg / pistol 60 dmg

## Project Structure

```
game/
  index.html          canvas shell
  js/data.js          rooms, doors, items, tuning
  js/sim.js           movement+doors, combat, ghost AI, pickups
  js/render.js        renderer: floors, doors, entities, HUD
  js/game.js          input, mouse aim, loop
  tests/smoke.js      24-check headless suite
wiki/                 source-evidence wiki
docs/                 build plan, known issues, playtest notes
```

## Roadmap / Known Issues

Known gaps:

- **All gameplay is invented** — the beta disc was never run; the
  tribute extrapolates from the original's documented fiction
  (estate, ritual, keys, artifacts, ghosts)
- **Ghost pathfinding is steer-and-slide** — they can catch on wall
  corners; the mansion's open halls make this rare
- **Door camping is possible** — a ghost parked in a doorway can
  body-block until killed; this is pressure, not a bug, but may
  feel unfair
- **No audio** — the CD-XA track's filmed sequences are not
  reproduced; presentation is visual-only
- **Single difficulty** — no easy/hard variants; the beta's actual
  difficulty curve is unknown

Possible extensions: servant/guest/creature enemy types per the
original's fiction, ritual-item weapons, a sanity meter, the
filmed-sequence intro, and multiple mansion layouts.

## Background

The artifact is a fascinating preservation case: a review pressing
of a game that never shipped — Acclaim licensed three Studio 3DO
titles for console ports and Killing Time was the only one that
never made it. The disc sits in the batch as proof that "cancelled"
means "exists somewhere": a Mitsui Gold CD-R labeled "PSX SAMPLE"
with a working SLUS executable and a CD-XA movie track. Everything
the generated docs could confirm — boot serial, track layout,
region, date — is cited in `wiki/`; everything else is clearly
labeled tribute invention.

## Credits

- Game design and code: generated tribute for the game-factory batch
- Disc identification: Redump/Hidden Palace records for SLUS-003.90
- Fiction basis: Studio 3DO's original Killing Time documentation

## Disclaimer

This is an unofficial fan tribute for preservation and educational
purposes, not affiliated with Studio 3DO, LJN, Acclaim, or The 3DO
Company. The disc image is not included or redistributed; all code,
art direction, and gameplay here are original work inspired by the
documented fiction.

## License

MIT — see [LICENSE](LICENSE).
