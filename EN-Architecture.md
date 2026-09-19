<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Architecture -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Architecture

## High-level model

```text
                         LeoMiniGames Shell
                                |
           +--------------------+-------------------+
           |                    |                   |
     Built-in plugins      Installed RCC      Developer RCC
           |                    |              session-only
           +--------------------+-------------------+
                                |
                       Game Host / Runtime
                                |
 +-------------------------------------------------------------------+
 | Theme | I18n | Save | Audio | Haptics | Input | Lifecycle        |
 | Stats | Achievements | Events | Random | Resources | Diagnostics  |
 +-------------------------------------------------------------------+
                                |
                       game-scoped facades
                                |
                       External QQmlEngine
```

The shell owns global settings, package installation, trust metadata, paths and top-level lifecycle. External game QML receives a constrained service surface rather than raw application internals.

## Runtime separation

Built-in games are compiled Qt plugins. Downloaded games are normally RCC/QML packages. External QML executes in a separate engine and is mounted inside a game namespace. The runtime translates old public call shapes into scoped adapters where compatibility requires it.

## Compatibility adapters

v0.7.0 supports:

- v0.5/v0.6 packages with missing modern API metadata;
- legacy `/mods/<id>` RCC prefix only when namespace-contained;
- legacy context names such as `Settings`, `Lang`, `Audio`, `App`, `GameTheme` and `Lifecycle` through constrained facades.

The goal is to preserve supported behavior without re-exposing package install/remove APIs, arbitrary filesystem access or mutable host security state.

## Persistence boundaries

- app/global preferences → `SettingsManager` / QSettings;
- per-game preferences → `GameSettings`;
- durable gameplay state → `GameSave`;
- statistics → `GameStats`;
- achievements → `Achievements`.

## Trust boundaries

Package metadata can describe requested capabilities, but it cannot self-assign YoungLion Official, Verified or Native/L3 authority. Trust provenance is resolved outside package-controlled manifest text.

See [Publisher Trust & Security](EN-Publisher-Trust-Security).
