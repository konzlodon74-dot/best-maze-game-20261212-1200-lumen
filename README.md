# Lumen Labyrinth

[![make.fun](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/c/best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/konzlodon74-dot/best-maze-game-20261212-1200-lumen/rank.svg)](https://make.fun/c/best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/konzlodon74-dot/best-maze-game-20261212-1200-lumen/reward.svg)](https://make.fun/c/best-maze-game-20261212-1200)

Entry for the make.fun best maze game bounty: https://make.fun/c/best-maze-game-20261212-1200

A timed neon maze run in a single HTML file. You are a lantern runner lost in a
seeded labyrinth: collect every lumen shard to unlock the exit portal, dodge the
patrolling sentries (a touch costs a life and adds 10 seconds to your clock),
and watch the map fill in as you explore. Five levels of growing mazes, each
timed and step-counted against a par time, with a star rating at the exit.

## How to play

- **WASD / arrow keys** - run the corridors (smooth movement, wall sliding)
- **Mouse click** - click any corridor and pathfind straight to it, with a dotted route preview
- **Shift** - sprint, draining the stamina bar
- **P** pause, **R** restart level, **M** mute, **Enter** start / next level
- **1 / 2 / 3** on the title screen pick Scout, Runner or Phantom difficulty

The compass arrow beside the runner points at the nearest shard (or the open
exit) with its distance. Explored corridors glow bright; the minimap on the
right records only what you have actually seen, including shards, sentries and
the exit once discovered.

## Features

- Procedural seeded mazes (recursive backtracker with braided loops), 5 levels
  growing from 15 to 23 cells wide, more and faster sentries as you descend
- Fog-of-war minimap that fills as you explore, with a camera viewport rectangle
  and an explored-percentage readout
- Shard-locked exit portal, hunting sentries with vision cones, sprint stamina,
  breadcrumb trail, particles, screen shake and a lantern vignette
- Timed and step-counted runs with par times, speed bonuses and star ratings
- Three difficulties, pause / restart / game-over / victory screens
- WebAudio sound effects synthesized in code (no audio files), mutable with M
- Zero network requests: all CSS and JavaScript inline in `game/index.html`

## Run it

Serve the `game/` folder with any static server, or from this repo:

```sh
node serve.ts        # then open http://localhost:8080
```

Hand-in check (writes `out/dossier.json`):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real renders of the game (title over a live
maze, mid-run with a hunting sentry, and the level-clear screen), staged with
the built-in `?shot=start|play|end&seed=7` hooks listed in `shots.json`.
The same seed always rebuilds the same labyrinth, so a run can be shared and
raced: `game/index.html?seed=7` starts level 1 of that exact maze.
