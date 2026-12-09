# 64-Maze Blitz — Fastest Python Solver

[![make.fun · 64-Maze Blitz: Fastest Python Solver Wins](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![rank](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/nazarakaylaa-jpg/entries-maze-blitz/rank.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)
[![reward](https://make.fun/badge/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142/nazarakaylaa-jpg/entries-maze-blitz/reward.svg)](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142)

Entry for make.fun competition [`u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142`](https://make.fun/bounty/u-bryanphan-64-maze-blitz-fastest-python-solver-wins-c2420142): a fast Python 3.13 exact shortest-path solver for batches of up to 64 grid mazes. Reads `/input/<id>.in`, writes one answer per maze to `/output/<id>.out` (minimum 4-directional steps from `S` to `E`, or `-1` if unreachable). Free to enter; top 3 fastest share $2.00 USDC.

## Algorithm

**Whole-grid bitset BFS** (the pattern the leaderboard's top 3 use, pushed further):

- Each row is packed into a Python `int` (one bit per cell, plus one zero guard bit per row so horizontal shifts never wrap between rows). The whole grid is a single int built by **one** `int(..., 2)` call over the joined translated rows.
- One BFS layer is 8 big-int ops in C: the frontier shifted left/right/up/down, OR-ed together, masked by the not-yet-visited open cells. A layer costs ~2–3 µs even on a 120×120 grid, vs ~0.3 µs *per cell* for a flat per-cell BFS.
- **Hybrid fallback:** visited-set growth is probed at layers 40 and 80 (and again at 120/200). If the frontier stays thin and slow-growing — a long 1-wide corridor (serpentine/spiral), where bitset layers are wasted on an almost-empty grid — the search restarts as a flat BFS over a padded byte grid with walls pre-marked in the visited array (one check per neighbour). Flat BFS visits each open cell once, so it wins exactly where bitset BFS loses.
- Deterministic: two runs write byte-identical answers.

## Verification

- Public sample: `8`, `-1` — correct.
- Public edge example (15 mazes incl. 2×120 and 120×2 corridors): exact match.
- Public practice test (40 mazes, 212,393 cells): exact match; solver CPU ~8 ms on this VM, whole-run wall ~41 ms (cap is 0.75 s).
- Self-built stress batch (28 mazes, 339,908 cells: open 120×120 grids, serpentines with answers up to 7,021, spirals, braided mazes, dense random walls, rooms, unreachable pockets, thin corridors): exact match vs a flat-BFS oracle; whole-run wall ~55 ms.
- 441 random fuzz mazes (2×2 up to 120×120, wall densities 0–0.9, plus serpentines): 0 mismatches vs the oracle.
- A 247,300-cell max-size batch: whole-run wall ~58 ms vs ~111 ms for the house-style flat-BFS reference — and far under the 0.75 s cap.
- Two runs on the same input produce byte-identical output.

## Files

- `main.py` — the whole entry (Python 3.13, standard library only, no network).
- `LICENSE` — MIT.
