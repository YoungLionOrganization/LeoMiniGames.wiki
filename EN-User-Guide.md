<!-- LMG-WIKI: v0.7.0 | locale=EN | page=User-Guide -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# User guide

## Library and content

The Library combines built-in games and installed/catalog content while preserving the difference between host-shipped plugins and external packages. Installing an external package does not make it a native plugin.

## Settings

Application-wide preferences belong to the host settings system. Examples include language, global audio preferences and interface behavior. Individual games may expose game-scoped settings such as difficulty, hint preference or control layout.

Progress such as level, coins, inventory, quest state or world state belongs to game save data, not ordinary settings.

## Themes

Only one theme is active at a time. Themes control semantic presentation values such as backgrounds, surfaces, text, borders, spacing, radius, typography and motion tokens. Themes do not own gameplay rules.

## Offline behavior

Built-in games are intended to remain usable without the catalog. A game that implements time-based progression should calculate offline progression from durable timestamps and should not depend on thousands of UI updates while catching up.

## Updates and compatibility

v0.7.0 is compatibility-first. A package without modern `api_version` metadata can still be treated as a legacy package when it otherwise follows a supported contract. Compatibility does not restore unsafe private host access.

## When something fails

Use [Troubleshooting](EN-Troubleshooting). For local packages, Developer Lab diagnostics should be your first stop.
