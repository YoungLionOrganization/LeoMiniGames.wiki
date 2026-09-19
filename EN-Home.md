<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Home -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# English documentation

LeoMiniGames is a modular Qt 6 / Qt Quick mini-game launcher, runtime and content ecosystem. v0.7.0 focuses on **compatibility, scoped services, package validation and a safer SDK** without arbitrarily breaking supported v0.5/v0.6 RCC content.

## Start here

| You are... | Read |
|---|---|
| Player | [Getting Started](EN-Getting-Started) → [User Guide](EN-User-Guide) |
| Game/mod developer | [Developer Guide](EN-Developer-Guide) → [RCC Package Format](EN-RCC-Package-Format) → [Host Services](EN-Host-Services) |
| Theme author | [Theme System](EN-Theme-System) |
| Translator | [Localization](EN-Localization) |
| Publisher | [Publisher Trust & Security](EN-Publisher-Trust-Security) |
| Maintainer/release engineer | [Architecture](EN-Architecture) → [Building & Releases](EN-Building-Releases) |

## v0.7.0 in one paragraph

Modern packages can negotiate API versions and required capabilities, while legacy packages may continue through compatibility facades. Downloadable RCC/QML content is validated, mounted in a game namespace and executed with game-scoped services. Theme, save, localization, audio, haptics, input, lifecycle, statistics, achievements and diagnostics are host-owned services. Publisher verification and Native/L3 authority are trust decisions, not manifest flags.

## Important terminology

- **Built-in game:** C++/Qt plugin shipped with the application.
- **RCC game/mod:** downloadable QML/JavaScript/resource package.
- **Level 1:** legacy/basic RCC contract.
- **Level 2:** modern RCC with host services.
- **Level 3 / Native:** reviewed native C++/Qt extension with explicit trust.
- **Theme:** data-only RCC presentation package, separate from games/mods.
- **Canonical docs:** English wiki pages and repository contracts.
