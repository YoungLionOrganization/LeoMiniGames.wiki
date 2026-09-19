<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Host-Services -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Host service API

Modern external packages use context services rather than application internals.

## `GameSettings`

Per-game settings namespace `games/<gameId>/settings/...`.

Core operations: `value`, `setValue`, `contains`, `remove`, `clear`. Use for difficulty, music/SFX preference, sensitivity, hints, control layout and similar preferences.

## `GameSave`

Core operations include `get`, `set`, `remove`, `contains`, `save`, `load`, slot management, `autosave`, backup restore and ordered schema migrations. Payloads are stored in checksummed `.lmgsave` files.

## `Lifecycle`

The runtime recognizes `load`, `start`, `pause`, `resume`, `background`, `foreground`, `save`, `close` and `unload`. Legacy games may omit handlers.

## `GameInput`

Action-based input with press/release/value operations and action signals. Standard actions include movement, jump, fire and pause. The host centralizes physical input handling so packages should not duplicate layout-specific WASD logic.

## `Viewport`

Provides safe dimensions, safe-area insets, density and orientation state. Geometry is clamped positive to prevent zero/negative initialization errors.

## `GameAudio`

Provides effects, preload, music, pause/resume and group volume. Standard groups include SFX, Music, UI and Ambient. Treat audio as optional.

## `Haptics`

`light`, `medium`, `heavy`, `pulse`. Unsupported platforms should behave as a no-op.

## `GameI18n`

Resolution order: requested locale → language base → plugin default locale → English → explicit fallback/key.

## `GameStats` and `Achievements`

Local game-scoped statistics, counters, high scores, total time, unlock and progress surfaces.

## `GameLogger`

Structured diagnostics with level/message/source/line and package identity context.

## `GameTheme`

Semantic `value`, `number`, `color` and `surface` lookups. Use it instead of importing private application QML.

## `GameRandom`, `GameClock`, `GameEvents`

Deterministic random service, lifecycle-friendly gameplay clock and a local event bus for decoupling systems inside one game.
