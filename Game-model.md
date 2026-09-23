# Game model

The rules of play live in `lib/game/` as plain Dart, like the [Engine](Engine): no Flutter, no randomness (`test/guards/game_imports_test.dart` allows core Dart and the engine barrel only). A `GameState` is an immutable value; every verb returns a new state, or the same one when the verb does not apply. The board screen's controller (in `lib/ui/`) holds the current state and renders it.

## Settings

`GameSettings` holds the two choices from the setup screen and the board-affecting toggles from Settings:

| Setting | Values | Default |
|---|---|---|
| `strikeMode` | Zen, 3, 5, No limit | 3 |
| `announce` | Immediately, At the end | Immediately |
| `autoNotes` · `autoClear` · `conflicts` · `hintWhy` | on/off | off · on · on · on |
| `hlSame` · `hlUnit` · `dimDone` · `showTimer` · `bigDigits` | on/off | on · on · on · on · off |

`GameSettings.fromToggles(map)` reads a missing key as its default, exactly as the design's `opt()`.

## Verbs

| Verb | Does | No-op when |
|---|---|---|
| `select(i)` | selects, or deselects the selected cell; keeps the notice | paused |
| `place(v)` | sets the value (same value again clears it); in note mode toggles a pencil mark | nothing selected, a given, won, lost, paused; a mark on a filled cell |
| `erase()` | clears value and marks | as `place` |
| `undo()` / `redo()` | 120 steps; undo clears won/lost/notice, redo derives them again | empty stack, paused |
| `toggleNoteMode()` | flips note mode (auto-notes overrides it) | paused |
| `check()` | marks wrong entries, says how many or how many cells to go | won, lost, paused |
| `hint()` | selects the easiest cell and explains it | won, lost, paused, full |
| `pause()` / `resume()` | | |
| `tick()` | one second of play | paused, won, lost |
| `restart()` | the same board from the start, settings kept | |
| `newDeal(seeds)` | returns the request for a fresh board, same size and band | |
| `withSettings(s)` | applies settings mid-game | |

## Rules worth knowing

- **Mistakes** count whenever the strike mode counts them (not in Zen), in either announce mode; "Immediately" also shows the MISTAKE notice. Reaching the limit (3 or 5) loses.
- **Wrong entries are tinted** only when `showWrong`: never in Zen; always when announced immediately; otherwise after Check or a full grid.
- **A full grid** that is correct wins with no Check; with wrong entries it reveals them and says GRID FULL, and fixing the last one wins.
- **Auto-clear** removes a placed value from its peers' pencil marks; **auto-notes** keeps every empty cell marked with its candidates after every change.
- Divergences from the design's prototype, decided in planning: a pencil mark on a filled cell does nothing; Zen's GRID FULL message does not mention red; redo of a fatal entry loses again; nothing but the pause card's actions works while paused; lowering the strike limit mid-game loses only on the next wrong entry.
