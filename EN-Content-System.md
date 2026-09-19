<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Content-System -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Games, mods, themes and plugin levels

## Content types

| Content | Typical format | Runtime |
|---|---|---|
| Built-in game | C++/Qt plugin | Host-shipped |
| Level 1 RCC | QML/JS/resources | Legacy/basic sandbox |
| Level 2 RCC | QML/JS/resources + host services | Modern sandbox |
| Theme | data-only RCC | Theme runtime |
| Developer RCC | local RCC | Session-only test mount |
| Level 3 / Native | reviewed native C++/Qt | Explicitly trusted |

Plugin level is a **capability/trust boundary**, not a quality rating.

## Level 1

Best for self-contained 2D games such as Tic-Tac-Toe, Sudoku, Minesweeper, Blackjack, Snake and simple arcade titles. It does not receive arbitrary native code.

## Level 2

Still RCC/QML/JavaScript, but can use host services: GameSave, GameSettings, lifecycle, input, viewport, audio, haptics, i18n, stats, achievements, diagnostics, GameTheme, GameRandom, GameClock and GameEvents.

Match-3, deck builders, roguelites, visual novels, tower defense, management/factory games and moderate farming/RPG games fit well when designed around Qt Quick and data-driven systems.

## Level 3 / Trusted Native

For reviewed native extensions that need heavier simulation, specialized libraries or performance-sensitive integration. Level 3 does not imply unrestricted OS/process/filesystem access; policy and platform constraints still apply.

## Themes are separate

Themes are data-only packages. They may change presentation tokens and surfaces, but must not silently change scoring, RNG, board sizes, economy or other gameplay rules.
