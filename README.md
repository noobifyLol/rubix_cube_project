# Rubik's Cube Solver

![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

A 3D Rubik's Cube in the browser that can solve itself. Turn the faces, scramble it, then ask for a plan and watch the solution play out on the cube.

**[Try it live](https://rubix-cube-project-zeta.vercel.app/)**

![The app finding a five-move plan and playing it on the 3D cube](docs/images/solve-demo.gif)

## Why I built it

I saw a demo of 3D rendering in a web browser and wanted to make something like it. I can't solve a real Rubik's Cube by hand, so I decided to write a program that could.

The 3D cube came together in days. The solver was the hard part: for a while it failed on about two out of three scrambles, and I couldn't tell which part was causing it. **[How I found the bug](docs/DEBUGGING_STORY.md)** is the most interesting part of this project.

## What it does

- **3D cube** you can orbit and zoom, with animated face turns
- **2D unfolded view** showing all six faces at once
- **Automatic solver** that shows its plan before playing it, at 0.5x, 1x or 2x speed
- **Keyboard and on-screen controls**, with layouts for smaller screens
- **Batch Test** button that solves 10 random scrambles and logs the results to the browser console

### Controls

| Input | Action |
| --- | --- |
| `U` `D` `L` `R` `F` `B` | Turn that face clockwise |
| `Shift` + the same key | Turn that face counter-clockwise |
| Drag / scroll on the cube | Orbit / zoom |
| **Scramble** | Apply 8 random moves to a solved cube |
| **Find Plan**, then **Play Plan** | Calculate a solution, then animate it |
| **Iso View** | Reset the camera |

## Run it locally

You need [Node.js](https://nodejs.org/) 20.19+ or 22.12+. The app lives in the `rubixCube` folder, so run the commands from there:

```bash
git clone https://github.com/noobifyLol/rubix_cube_project.git
cd rubix_cube_project/rubixCube
npm install
npm run dev
```

Then open the address it prints, normally <http://localhost:5173>.

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Type-check and build into `dist/` |
| `npm run preview` | Serve the built version |
| `npm run lint` | Run ESLint |

## How it works

The solver uses **Thistlethwaite's algorithm**. Instead of searching all 4.3 × 10¹⁹ cube positions at once, it works through four smaller goals. After each one, fewer kinds of turn are needed, until half-turns alone can finish the cube.

```mermaid
flowchart LR
    A[Scrambled] -->|Phase 1| B[Edges oriented]
    B -->|Phase 2| C[Corners oriented,<br/>middle edges in the middle layer]
    C -->|Phase 3| D[Solvable with<br/>half-turns only]
    D -->|Phase 4| E[Solved]
```

It runs in a Web Worker, so the 3D view keeps moving while it searches.

### Results

I ran the solver from just before the final fix and the current one on the same 1,000 random 20-move scrambles:

| | Before the fix | Now |
| --- | --- | --- |
| Solved by the algorithm | 347 (34.7%) | **1,000 (100%)** |
| Typical (median) time | — | about 20 ms |
| Slowest solve | — | about 0.65 s |

Solutions average about 33 moves, and the longest seen was 40. Every solution was checked by applying it to the scrambled cube. Times are from one PC running Node.js, so yours will differ.

## Documentation

| Document | Read it for |
| --- | --- |
| [Debugging story](docs/DEBUGGING_STORY.md) | How the project progressed, with screenshots, and how the solver bug was found |
| [Solver](docs/SOLVER.md) | The four phases, the search and the lookup tables |
| [Architecture](docs/ARCHITECTURE.md) | Where the code lives, how data moves through the app, and known issues |

## Built with

React 19, TypeScript, Three.js, Vite and Web Workers. Deployed on Vercel.

Made by **Prince**.
