# Architecture

Everything runs in the browser. There is no backend, database or API.

## How the parts connect

```mermaid
flowchart TD
    Input[Buttons and keyboard] --> App["App.tsx<br/>owns the cube state"]
    App -->|cube state and current move| Renderer["CubeRenderer.tsx<br/>Three.js"]
    Renderer -->|animation finished| App
    App --> Flat[2D unfolded view]
    App -->|solve request| Worker["solverWorker.ts<br/>Web Worker"]
    Worker --> Solver[thistlethwaite.ts]
    Worker -->|plan or error| App
```

**Making a move:** `App` asks the renderer to animate the turn. When the animation ends, the renderer tells `App`, which updates the cube state. Both views then redraw from that state.

**Solving:** `App` sends the cube and its move history to the worker with a request ID. The worker replies with a plan and how long it took. **Play Plan** then queues the moves and animates them one at a time.

## Where things are

```text
rubix_cube_project/
├── README.md
├── docs/                          Documentation and screenshots
└── rubixCube/                     The app
    ├── src/
    │   ├── App.tsx                Main screen, cube state, playback, batch test
    │   ├── App.css                Styles and responsive layouts
    │   ├── algorithms/
    │   │   ├── thistlethwaite.ts  The solver in use
    │   │   ├── legacyKociemba.ts  The earlier two-phase solver, not used
    │   │   └── test.md            Hand-written test notes
    │   ├── components/
    │   │   ├── CubeRenderer.tsx   3D scene and turn animation
    │   │   └── Controls.tsx       Move buttons
    │   ├── data/
    │   │   └── pruning-tables.json  Phase 1 and 2 lookup tables
    │   ├── hooks/
    │   │   └── useInteraction.ts  Keyboard shortcuts
    │   ├── logic/
    │   │   ├── cubeLogic.ts       Sticker state, moves, scrambles, hints
    │   │   └── cubieState.ts      Piece state used by the solver
    │   └── workers/               Solver worker and its message types
    ├── scripts/                   Lookup table check
    └── legacy_kociemba/           Older solver files, kept for reference
```

## Design choices

**One source of truth.** `App` owns the cube state and the renderer only draws it. After each turn, the 27 blocks return to their original positions and are recoloured, so small rotation errors can't build up.

**Moves return a new cube.** `applyMove` never changes the cube it's given. The solver depends on this, because it tries many moves and has to back out of them safely.

**The solver has its own thread.** A slow search can't freeze the page. If a new request arrives, the older one is dropped.

**Lookup tables use typed arrays.** The larger tables hold millions of small numbers, and an `Int8Array` stores each one in a single byte.

## Building and deploying

`npm run build` type-checks the code and writes the site to `rubixCube/dist`. The live site is hosted on Vercel.

`pruning-tables.json` is committed to the repository. `npm run build:pruning-tables` only checks that the file is valid; it doesn't create it, so don't delete it.

## Known issues

- **Fast input drops moves.** A move made while another is still animating (about 0.3 seconds) replaces it. The dropped move is still added to the history, so the history can disagree with the cube.
- **Batch Test counts fallbacks as solved.** Look for `SOLVER_ERROR_03` in the console instead of relying on the summary line.
- **The Phase 3 table is slightly incomplete.** Its queue holds 2,000,000 states, but the full table needs 2,822,400, so about 7% of entries are missing. The solver uses an estimate of 10 for those. In a test with a larger queue, speed was about the same and every scramble was still solved.
- **Hints are general.** They depend on how many stickers are out of place, not on the solver.
- **The timer never stops**, even when the cube is solved.
- **There is no automated test suite.** Testing is done with the Batch Test button.
- **Some dependencies are unused:** `gsap` in the app, and everything in the root `package.json`, including `cube-solver`.
