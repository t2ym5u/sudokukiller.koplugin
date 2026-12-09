# Changelog

All notable changes to this project will be documented in this file.

## [1.11.2] - 2026-12-09

### Changed
- Picks up sudoku-common 1.17.0: in the board zoom several short drags add
  up.

## [1.11.1] - 2026-12-09

### Changed
- Picks up sudoku-common 1.16.0: on small cells (16×16, and 12×12 on a
  6-inch reader) a zoom shows part of the grid magnified; board refreshes go
  through the screen.

## [1.11.0] - 2026-12-09

### Added
- Thick grid lines from the shared Display setting (title-bar menu →
  Display) also thicken this board's grid, box and cage lines.

### Changed
- Picks up sudoku-common 1.15.0: Records (puzzles solved, best times,
  streaks), Daily Challenge solves counted, and the shared Display setting.


## [1.10.4] - 2026-11-30

### Changed
- Picks up sudoku-common 1.14.0: cell constraints and pair rules for the new
  sudoku variants, and a way for each game to name its own rule in hints. No
  change to this game.

## [1.10.3] - 2026-11-26

### Changed
- Plugin Manager shows this plugin's description in French, Spanish and
  German: its translations are now in i18n_fr.lua, where the catalogue
  (manifest.json) picks them up.

## [1.10.2] - 2026-11-24

### Changed
- The game is saved a few seconds after a move instead of after every one (a
  full rewrite of the settings file each time), and at once on close,
  suspend or power-off. Needs sudoku-common 1.12.0.

## [1.10.1] - 2026-11-24

### Changed
- Picks up sudoku-common 1.11.0: with the Dashboard installed, the title
  bar's close icon becomes a house that goes back to it.

## [1.10.0] - 2026-11-09

### Changed
- Hard and Expert no longer need guessing, and every grid has exactly one
  solution. They used to carry no given digit at all, as in a book Killer,
  but random cages alone almost never decide the grid: some grids even had
  two solutions, and the right one was refused. They now get the few given
  digits the cages cannot do without (about 17 on Hard and 14 on Expert,
  against 20 on Medium) and ask for more cage reasoning (up to 16 and 24
  steps, against 8). Their cages are now at most 5 cells (6 and 7 before).
  Easy and Medium grids are unchanged.
- The Hint now works on every level.
- The difficulty menu no longer shows a cage count next to each level:
  with the given digits, the counts overlap and no longer tell levels apart.

## [1.9.3] - 2026-11-07

### Changed
- Thicker grid lines, easier to read on e-ink: cage borders, cell lines
  and the dashed 3×3 box lines are now 2 px instead of 1 px, and the outer
  border 3 px instead of 2 px.

## [1.9.2] - 2026-11-06

### Changed
- Shared sudoku-common 1.9.0 (harder Medium/Hard/Expert in the other sudoku
  games). Killer grids, their generation and hints are unchanged.

## [1.9.1] - 2026-11-06

### Fixed
- Easy and Medium grids no longer show a cage cut in two: 1.9.0 could turn
  a cell in the middle of a cage into a given digit, leaving two separate
  pieces under one sum (most new grids had one). Givens are now only taken
  where the rest of the cage stays in one piece.
- A game saved with 1.9.0 is repaired when it opens: each piece of a cut
  cage becomes its own cage with its own sum, and your digits and notes
  are kept.

## [1.9.0] - 2026-11-05

### Changed
- Easy is really easy now, and Medium sits between Easy and Hard. Easy and
  Medium used to ask for the same amount of cage reasoning (about 12 steps
  of working out which digits fit a cage, per grid), and Easy even dealt
  fewer given digits. Easy now asks for at most 3 such steps (about 2 on
  average, with 22 given digits), Medium at most 8 (about 6, with 19 given
  digits); Hard needs about 14. The given digits are also spread over the
  grid instead of piling up in the top rows.

## [1.8.1] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.8.0] - 2026-11-04

### Changed
- Shared sudoku-common 1.7.0 (faster clue digging for the other sudoku
  games). Killer puzzles, their generation and hints are unchanged.
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.
- Uses less memory: the cage generator's working tables (about 350 KB) are
  built when a grid is generated and freed when the game closes.

## [1.7.0] - 2026-11-04

### Changed
- New games are dealt in a blink instead of seconds, with the same cages:
  the check that a cage layout has a single solution now works out which
  digits each cage can still take once per cage, from precomputed sum
  bounds, instead of building and sorting a list for every cell and digit at
  every step. Worst case on a desktop: Hard 4.3 s → 20 ms, Expert 3.8 s →
  15 ms, Medium 825 → 50 ms, Easy 229 → 20 ms -- on a Kobo, Hard went from
  close to two minutes to about half a second.
- The Easy/Medium "solvable without guessing" check walks the cage cells
  instead of listing every digit combination and permutation (same verdicts,
  about twice as fast).
- Shared sudoku-common 1.6.0: the deduction check behind every clue the
  generator digs out runs about twice as fast, with exactly the same
  deductions, so a given seed still deals the same puzzle.

## [1.6.0] - 2026-11-02

### Changed
- Listed under **Tools → Games → Sudoku** with the rest of the collection
  instead of its own Tools entry. Installed without any other game, it keeps
  its own entry.

## [1.5.0] - 2026-10-30

### Changed
- Redesigned play screen (sudoku-common 1.5.0): the board is larger, filling
  the room the controls leave, with the digits 1-9 on one even row and Note /
  Erase / Check / Hint / Undo in a full-width bar under the status line.
- The status line reads "9×9 · Medium · Empty: 45 · Cage: 2/3, sum 9/15"
  (the cage under the selection) and wraps in landscape instead of being cut
  off.
- The title-bar menu shows "Difficulty: …" and "Show solution" / "Hide
  solution" (was "Diff: …" and "Show result" / "Hide result"), like every
  other game.
- Once the puzzle is solved, the tool bar shows "New game" in place of
  Note/Erase/Check/Hint/Undo; an Undo that un-solves the grid brings the tools
  back.

### Fixed
- Digits overflowed their cells: the shared font fit accepted every size.
  Digits and notes now fit their cell on every screen.
- Cage sums were sized from pixels and then scaled again for the screen's
  DPI, so they came out at a different fraction of the cell on every device
  (barely legible on small ones). They are now fitted to the cell's corner.

## [1.4.1] - 2026-10-02

### Fixed
- Restored the hint and status translations. This plugin shipped its own
  `i18n.lua` carrying 28 strings -- the hint explanations, "Tap a cell, then
  pick a number.", "There is a wrong value on the board." and the technique
  names. `package.loaded` is keyed by module name alone, so every
  `require("i18n")` on the device resolves to one module and the first plugin
  loaded wins it. Every plugin's `i18n_fr.lua` merges into that one shared
  table, where plugins silently overwrite each other's translations. On any
  install that also had an alphabetically earlier plugin, this plugin's module
  was never the one consulted and those 28 strings rendered in English even in
  French. They now live in `i18n_fr.lua`, which is merged into whichever
  module won, so they resolve either way. `i18n.lua` stays as the fallback for
  an install carrying no other plugin, but holds no strings of its own any
  more.

## [1.4.0] - 2026-10-01

### Added
- Play sessions are now recorded in the shared `game_stats.lua`, so the game
  finally appears in Dashboard's statistics. Every variant tracked its own
  saved grid but none of them ever reported a session, which is why they were
  all missing from the "most played" list however long you had played.
- `stopPlugin()` and `deletePluginSettings()`, the hooks KOReader 2026.07
  calls when a plugin is deleted from the device (PR #15240): the first closes
  an open game screen, the second drops this game's statistics row.

## [1.3.1] - 2026-09-30

### Fixed
- A digit conflicting with another was meant to stand out, but was painted
  with `Blitbuffer.COLOR_RED` -- a constant KOReader does not define. Its
  palette is greyscale only, so the colour came out `nil` and `renderUtf8Text`
  fell back to black: exactly the colour of a given digit. The conflict was
  invisible. It is now signalled by shape rather than colour -- the digit turns
  bold and gets a bar underneath it.
- The plugin declared `name = "killer_sudoku"` while living in
  `sudokukiller.koplugin`. Since KOReader 2026.03 (PR #15096) PluginLoader
  keys a plugin on its directory name and overwrites whatever the plugin
  declares, so the mismatch only served to confuse every tool that reads the
  id. It is now `sudokukiller`, and an existing `killer_sudoku.lua` settings
  file is renamed on first run so a saved grid is not lost.

## [1.3.0] - 2026-09-30

### Added
- **Hint** button, which this plugin could not have before. The shared solver
  now reads cage sums, so it plays the killer techniques rather than only the
  classic ones: cage combination analysis, a cage's last cell, and the 45 rule
  (innies and outies).
- Easy and Medium grids are now guaranteed solvable by deduction alone. They
  were not: measured before this, the classic solver placed under 1 of the
  65-80 empty cells, and even the cage-aware solver finished none of them until
  generation started checking. It now splits one more cell out as a given
  whenever the deduction stalls, until the grid is deducible — 0 of 4 before,
  4 of 4 after, at 16 given digits rather than 15.

### Note
- Hard and Expert deliberately keep no given digits at all, as a real Killer
  Sudoku does, and their cages alone do not decide the grid. They are left as
  they are — adding the givens they would need would make them a different
  puzzle — so the Hint button reports there that no purely logical step is
  available rather than inventing one.


## [1.2.19] - 2026-09-30

### Fixed
- The shared game UI now speaks French (and Spanish/German) again. Its strings
  were going straight to KOReader's gettext, which knows none of them, so
  messages like "Hide result to keep playing." stayed English whatever the
  device language.
- README claimed three difficulty levels; there have been four for a while.

### Note
- No **Hint** button here, unlike the other sudoku variants. A killer grid's
  information lives in its cage sums, which the shared logic solver does not
  model: classic deduction places under 1 of the 65-80 empty cells before
  stalling. The pure-deduction guarantee added to the other variants likewise
  does not apply, since this plugin has its own cage-based generator.

## [1.2.11] - 2026-07-29

### Fixed
- Easy and Medium puzzles could end up solvable only by guesswork —
  cage-sum constraints alone rarely produce a layout that a human can
  actually work through with standard deduction techniques (naked/hidden
  singles, cage-sum combos, the 45-rule). Added a human-solvability
  check plus a handful of deliberate "given" cage cells to guarantee
  Easy/Medium puzzles are solvable by deduction alone within a bounded
  retry budget. Hard and Expert are unchanged — guessing is still a
  normal part of solving those tiers.
