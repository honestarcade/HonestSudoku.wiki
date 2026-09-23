# Engine

The Sudoku engine lives in `lib/engine/` as plain Dart. It imports nothing from Flutter, so it runs in a background isolate and in tests without a device; `test/guards/engine_imports_test.dart` holds it to core Dart plus `package:meta`, and refuses `dart:math`'s `Random`. Everything is exported from `lib/engine/engine.dart`.

## API overview

| File | What it gives |
|---|---|
| `grid.dart` | `GridShape.mini/short/classic/monster` (4×4, 6×6, 9×9, 16×16), `symbolFor` (1–9 then A–G), `cellName` (`R<r>C<c>`) |
| `units.dart` | `unitsOf` (peers), `unitList` (rows, columns, boxes, named `row k`, `column k`, `this box`) |
| `candidates.dart` | `candidates(shape, values, index)`, as the design's prototype computes them |
| `solver.dart` | `countSolutions(limit:)`, `solve`, `isConsistent` |
| `rng.dart`, `full_grid.dart` | the design's seeded `rnd` and `fullGrid`, bit-for-bit |
| `generator.dart` | `carveToUniqueness(shape, seed)`, `generate(shape, seed, difficulty)`, progress thresholds 0.45 and 0.85 |
| `human_solver.dart`, `techniques/` | the grading ladder, `grade(shape, values)` |
| `difficulty.dart` | `Difficulty`, `supportedDifficulties`, `targetGivens` |
| `hint.dart`, `check.dart`, `strings.dart` | hints, the Check tool, every player-facing sentence |

Every function takes the `GridShape` explicitly; nothing infers it from a list's length. A board is a `List<int>` of length n², row-major, 0 for empty.

## Difficulty ladder

The grader solves the way a person would: it tries techniques easiest first, takes one step, and starts again from the top. A board's band is the band of the hardest technique it needed — never its givens count.

| Technique | Band |
|---|---|
| naked single, hidden single | Easy |
| pointing, claiming (locked candidates) | Medium |
| naked pair, hidden pair | Hard |
| naked triple, hidden triple, X-wing | Expert |
| anything else (`beyond`: swordfish, wings, chains, …) | Evil |

Triples are skipped on 4×4 (a subset of n−1 cells is a single seen the long way round) and X-wing needs at least 6×6. This ladder defines the bands; it is not calibrated against any published rating scale.

## Which sizes offer which bands

| Size | Bands |
|---|---|
| 4×4 | Easy |
| 6×6 | Easy, Medium, Hard |
| 9×9 | all five |
| 16×16 | all five |

The design's statistics show more (4×4 up to Hard, 6×6 up to Expert). The grader cannot prove those: every unique 4×4 board with at least 6 givens falls to naked singles (exhaustively checked), and no 6×6 board at the uniqueness limit needed Expert in 20 000 tries. A label the grader cannot prove is not shown. Asking for an unsupported pair throws `UnsupportedDifficulty` before any work. See `.n8/decisions.md` (2026-09-23) for the measurements.

## Target givens

`targetGivens = max(n + n ~/ 2, round(n² × keep))`, with the design's keep ratios. The setup screen shows this number; the board's band is still decided by the grader.

| | Easy 0.55 | Medium 0.46 | Hard 0.38 | Expert 0.31 | Evil 0.25 |
|---|---|---|---|---|---|
| 4×4 | 9 | 7 | 6 | 6 | 6 |
| 6×6 | 20 | 17 | 14 | 11 | 9 |
| 9×9 | 45 | 37 | 31 | 25 | 20 |
| 16×16 | 141 | 118 | 97 | 79 | 64 |

## How a board is generated

1. A full grid from the seed (the design's base pattern and shuffles).
2. Cells are emptied in one seeded order, each only if the board keeps exactly one solution and more than `n + n ~/ 2` givens.
3. For a difficulty: a removal is also reverted if it lifts the band above the request. Carving stops at the target count once the band is right, carries on below the target until it is, and an attempt that cannot reach the band — or ends above `ceil(target × 1.1)` — is discarded; the next attempt draws a new order from the same stream. Evil carves to the uniqueness limit and keeps the board only if it grades Evil.
4. The same seed, size and difficulty always give the same board (invariant 4); `test/fixtures/golden_boards.json` pins it.

Attempt limits (`defaultMaxAttempts`): 50 for 4×4, 10 000 for 6×6, 2 000 for 9×9, 200 for 16×16 — sized to the rarest band each shape offers.

## Hints and check

`nextHint` returns the first naked single in cell order, else the first hidden single walking units in the design's order, else a "harder step" that reveals the first empty cell's value. With explanations off, singles say only `Try R<r>C<c>.`. `check` lists wrong entries and counts cells to go. All sentences are in `strings.dart`, verbatim from the design (including `1 cells to go.`).

## Off-thread generation

`generateInIsolate(GenerationRequest(shape, seed, difficulty))` runs the generator in a background isolate and returns a stream: `GenerationProgress(fraction, phase)` events that never fall — `phase` is the loading screen's label, GENERATING below 45 %, CARVING GIVENS below 85 %, READY above — then exactly one `GenerationDone(puzzle)` or `GenerationFailedEvent(reason)`, and the stream closes.

- **Time ceiling.** `kGenerationCeiling` is 15 seconds. Past it the isolate is killed and the reason is `GenerationTimeout`. This is the documented fallback for a slow 16×16 request: the player gets a clear failure, never an endless spinner.
- **Cancel.** Cancelling the subscription (the player backs out of the loading screen) kills the isolate within 100 ms.
- **Failures are events, never stream errors:** `AttemptsExhausted` (the generator used every attempt, with the seed), `UnexpectedError` (anything else), `GenerationTimeout`. An unsupported size and difficulty throws `UnsupportedDifficulty` before any stream exists.
- The wrapper owns the clock and timer; the generator itself reads neither, which is what keeps it deterministic. The source guard allows the clock in `isolate_generator.dart` alone.

Host timings: `flutter test --tags bench` prints a table per size and band and asserts host medians (9×9 under 0.5 s, 16×16 Easy–Expert under 3 s, 16×16 Evil under 8 s). The phone budgets — 9×9 within 1 s, 16×16 within 5 s — are measured on hardware in M6.
