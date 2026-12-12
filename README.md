# maze-game

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/coblienk/maze-game/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/coblienk/maze-game/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**Lumen Labyrinth** — a neon maze run in a single HTML file. You are an orb of
light racing through a procedurally generated labyrinth to the green portal.
Every level the maze grows; five pink gems hide in the side passages; the
explorer map fills in as you chart the maze; every run is timed and counted
in steps, and stars reward a short route and a full gem sweep.

- Keyboard (arrows / WASD), mouse (click a cell to pathfind there), and an
  on-screen D-pad on small screens
- Smooth orb movement with a glowing trail, particle bursts, pulsing portal
- Best time per level kept in localStorage; restart, new maze, and pause
- No dependencies, no network: open `game/index.html` and play

## Run it

```sh
open game/index.html        # or serve the folder with any static server
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # hand-in build
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>
