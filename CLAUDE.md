# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

A pure-Python implementation of Simulated Annealing for the Asymmetric Travelling Salesman Problem (ATSP). ATSP runs on a directed graph: an edge may exist in only one direction, and `M[u][v]` need not equal `M[v][u]`. The only third-party dependency is `matplotlib` (used solely for plotting the learning curve).

## Commands

There is no build step, no test suite, and no linter. Everything runs as a plain script with one file argument.

```bash
# TSPLIB FULL_MATRIX .atsp input, single process (plots learning curve)
python tsplib_input.py ft53.atsp

# TSPLIB input, multiprocessing (usually finds better solutions)
python tsplib_multiprocess.py ft53.atsp

# Edge-array .txt input, single process
python array_input.py case_101.txt

# Edge-array input, multiprocessing
python array_multiprocess.py case_101.txt
```

Each script reads one file from `sys.argv[1]` and prints `OPTIMIZED COST:` followed by the tour (a node sequence starting and ending at 0). Because SA is randomized, every run differs and the best-known solution is not guaranteed.

## Architecture

The whole algorithm lives in `atsp.py` as the `SA` class. The four top-level scripts are thin I/O wrappers that parse a file into data, construct `SA`, and call `.solve()`.

**Two input shapes, one constructor.** `SA.__init__` branches on `isinstance(data[0], list)`:
- A list of rows → treated as a full distance matrix (TSPLIB path).
- A flat list of ints → `[n, U1, V1, W1, ...]` edge triples; missing edges default to `INF`. (README documents this format.)

Either way the result is an internal `self.M` matrix with non-edges set to `self.INF`.

**The wrappers map cleanly to the two formats × two execution modes:**
- `tsplib_input.py` / `tsplib_multiprocess.py` parse TSPLIB headers (`DIMENSION:`, `EDGE_WEIGHT_FORMAT:` must be `FULL_MATRIX`, `EDGE_WEIGHT_SECTION`) into a matrix. The first `EDGE_WEIGHT_SECTION` value is read as the `infinity` sentinel.
- `array_input.py` / `array_multiprocess.py` pass the flat int list straight through.

**The `solve()` loop is a tempering / reheating controller around `anneal()`.** This is the conceptual core and is non-obvious:
- `anneal()` runs one cool-down from `T_initial` to `T_stopping`, repeatedly calling `transform()` to generate ATSP-specific neighbor candidates and `accept()` to apply the Metropolis criterion.
- `solve()` wraps `anneal()` in an outer loop that **reheats** (resets `T` to `T_initial`) each iteration — each reheat is one "Temper" (a red dot on the learning plot).
- `fitness` / `control` form an adaptive counter: improvements raise `fitness`, stalls lower it, and the loop stops when `fitness` drops below 0 (subject to `iteration_bound`). `regulator` rescales the acceptance probability and is clamped to `regularization_bound`.

**`transform()` is the ATSP-aware neighbor generator** — not a generic 2-opt. It picks a pivot node `X`, then tries two move types (single-node reinsertion, and a pivot/neighbor swap), each gated by a feasibility check (`... < self.INF`) so it never proposes a move across a non-existent directed edge. This `INF` gating is what makes the asymmetric/directed case work.

**Multiprocessing model** (`*_multiprocess.py`): a fixed pool of `cores` worker `Process`es each run an independent `SA.solve()` with `silent_mode=True`, writing results to an `mp.Manager().Queue()`. As jobs finish, the best tour so far is fed back as the `initial_solution` (warm start) for newly spawned jobs, across `epoch` total jobs with `initial_fitness` incremented per job.

## Key conventions & gotchas

- **Node 0 is the fixed start/end.** `initialization()` (greedy nearest-neighbor via a heap) starts at 0, and `solve()`'s `sort_order` rotates the final tour to begin and end at 0.
- **`solve()` returns `(tour, cost)`.** A returned cost of `0` is the "no feasible solution" signal (best cost still exceeds `INF`); wrappers check `if res[1]:` before printing. Don't treat 0 as a real cost.
- **`regularization_bound` (especially its lower bound) is the most impactful tuning knob** and is data-set specific. Set `learning_plot=True` and inspect the curve: tempers should descend, not look random. See `atsp.py` docstrings and README for per-parameter guidance.
- **Tuning the multiprocess runs is done by editing the constants block** at the top of `*_multiprocess.py` (`cores`, `epoch`, `regb`, `initf`, `initc`) — there are no CLI flags for these.
- **`matplotlib` plotting blocks** (`plt.show()`); single-process scripts default to `learning_plot=True`, so they open a window and wait. Use `silent_mode`/the multiprocess path for headless runs.

## Data & reference files

- `ft53.atsp`, `case_101.txt` — example inputs (TSPLIB FULL_MATRIX and edge-array respectively).
- `ATSP_sol_ft53.txt`, `ATSP_sol_101.txt` — best-known / best-achieved solutions for comparison.
