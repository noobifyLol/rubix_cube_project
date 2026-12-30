# Solver

The solver is in [`thistlethwaite.ts`](../rubixCube/src/algorithms/thistlethwaite.ts). It takes any reachable cube and returns a list of moves. It doesn't need to know how the cube was scrambled.

## Representing the cube

The app stores the cube as 54 coloured stickers, which is convenient for drawing. The solver converts that into pieces ([`cubieState.ts`](../rubixCube/src/logic/cubieState.ts)), which is better for searching:

| Array | Length | Meaning |
| --- | --- | --- |
| `cp` | 8 | Which corner is in each position |
| `co` | 8 | How each corner is twisted (0, 1 or 2) |
| `ep` | 12 | Which edge is in each position |
| `eo` | 12 | Whether each edge is flipped (0 or 1) |

Positions are numbered in this order:

- **Corners 0–7:** URF, UFL, ULB, UBR, DFR, DLF, DBL, DRB
- **Edges 0–11:** UR, UF, UL, UB, DR, DF, DL, DB, FR, FL, BL, BR

## The four phases

Each phase reaches a goal that later phases can't undo, because they aren't allowed the turns that would break it.

| Phase | Name in the logs | Goal | Allowed turns |
| --- | --- | --- | --- |
| 1 | Edge Orientation | No edges flipped | All 18 |
| 2 | Corner Orientation + Slice | No corners twisted, and the four middle edges in the middle layer | No quarter-turns of F or B |
| 3 | Tetrads + Parity | Corners in place, edges in their own groups, even number of edge swaps | Half-turns, plus quarter-turns of U and D |
| 4 | Half-Turn Finish | Solved | Half-turns only |

The moves from all four phases are joined, and neighbouring turns of the same face are merged (`U U` becomes `U2`).

Phase 3 is stricter than the textbook version, which accepts any of the 96 corner arrangements that half-turns can solve. This one accepts only the solved arrangement. That guarantees Phase 4 can finish, but may cost a few extra moves. The [debugging story](DEBUGGING_STORY.md) explains why the change was made.

## Searching

Each phase uses **IDA\*** (iterative deepening A\*). It looks for a solution of length *n*, then *n + 1*, and so on, and abandons a path as soon as a lookup table says the goal is too far away.

It also skips pointless sequences, such as turning the same face twice in a row, and remembers positions it has already reached.

## Lookup tables

A table stores the minimum number of moves from a position to the phase's goal. The estimate must never be too high, or the search could throw away the right answer.

| Phase | Indexed by | Entries | Source |
| --- | --- | --- | --- |
| 1 | Edge orientation | 2,048 | `pruning-tables.json` |
| 2 | Corner orientation, and middle-edge positions | 2,187 and 495 | `pruning-tables.json` |
| 3 | Exact corner arrangement × edge groups and parity | 5,644,800 (about 5.6 MB) | Built when the worker starts |
| 4 | Corner arrangement × edge arrangement | 7,962,624 (about 8 MB), of which 663,552 are reachable | Built when the worker starts |

Building the Phase 3 and 4 tables took about 0.3 seconds in testing.

Phase 4 uses one combined table because each half-turn moves corners and edges together. Measuring them separately gave estimates that were far too low, so the search wasted time on short solutions that didn't exist.

## If a phase fails

1. Phases 1–3 are retried with a limit three moves deeper.
2. If that fails, the solver logs `SOLVER_ERROR_03` and a `DEBUG_DUMP` of the state.
3. If it was given the move history, it returns those moves reversed, marked `history-fallback`. Otherwise it returns nothing.

The app shows a fallback as a "History-backed plan". It didn't occur in any of the 4,000 scrambles tested for these docs.

| Log message | Meaning |
| --- | --- |
| `SOLVER_ERROR_01` | An odd number of edges are flipped, which is impossible on a real cube |
| `SOLVER_ERROR_02` | Corner and edge swaps don't match, which is also impossible |
| `SOLVER_ERROR_03` | A phase ran out of depth or time |

## Measured performance

1,000 random scrambles of each length, solved without any move history, in Node.js 24 on one PC:

| Scramble length | Solved | Average time | Median | 95th percentile | Slowest | Average solution |
| --- | --- | --- | --- | --- | --- | --- |
| 8 | 100% | 12.5 ms | 0.8 ms | 68 ms | 333 ms | 22.5 moves |
| 20 | 100% | 35.7 ms | 16.1 ms | 145 ms | 440 ms | 32.7 moves |
| 40 | 100% | 42.1 ms | 18.7 ms | 161 ms | 671 ms | 33.3 moves |

Every solution was applied to its scrambled cube to confirm that it worked. A second run of 1,000 20-move scrambles, used for the before-and-after comparison in the README, had a slowest solve of 645 ms.

The solutions are short but not optimal. Any cube can be solved in 20 moves or fewer, while this solver's longest was 40.
