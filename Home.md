# Honest Sudoku

A fully offline Sudoku game for phones, built with Flutter by Honest Arcade Apps.

The wiki grows with the project: architecture notes, conventions, and decisions land here as milestones are planned and executed. The plan lives in the repo's [GitHub Issues](https://github.com/honestarcade/HonestSudoku/issues) and the decision log in `.n8/decisions.md`.

## Where the project stands

**[v0.1.0](https://github.com/honestarcade/HonestSudoku/releases/tag/v0.1.0) shipped on 2026-09-22 — to the Play *internal* track, and it is not a game yet.**

What that release contains is the pipeline, not the Sudoku. A version tag re-runs the same gate a pull request gets, builds a signed bundle, scans the bundle's own bytes for Android permissions, checks the signing certificate against the one committed here, and only then uploads. The shipped bundle reports `no permissions declared (package com.honestarcade.sudoku)` — that is invariant 1 proven on the artifact rather than promised in a document. Version code 1021 was then promoted to the closed-testing (alpha) track, as a draft release, because the app has never been published.

- **M0 — Infrastructure**: done. Scaffold, signing, local gate.
- **M1 — CI**: the pipeline above, and fourteen rounds of adversarial verification of the guards that hold it. Open: five acceptance criteria that only a live release could prove, now proven, plus four carried medium-severity findings about the guards' own record-keeping.
- **M2 onwards**: the Sudoku engine, the board and play screens, persistence, brand and sound, accessibility, then launch.

There is no playable game in this release. The next milestone is the generator and solver.

## Where to look

- [README](https://github.com/honestarcade/HonestSudoku#readme): how to build, test, and lint.
- [SECURITY.md](https://github.com/honestarcade/HonestSudoku/blob/main/SECURITY.md): how to report a vulnerability.
- [Issues](https://github.com/honestarcade/HonestSudoku/issues): epics, stories, and milestones.
- [Engine](Engine): the Sudoku engine — API, difficulty ladder, which sizes offer which bands.
- [Game model](Game-model): the rules of play — settings, verbs, and where they differ from the prototype.
