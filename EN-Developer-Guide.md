<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Developer-Guide -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Developer guide

## Design rule

Prefer host services over parallel subsystems. A package should not create its own theme engine, save system or global settings store when the host already provides the capability.

## External QML rules

- Use QtQuick / QtQuick.Controls and public context services.
- Do not import the private `LeoMiniGames` QML module.
- Do not assume raw application paths are available.
- Treat optional services such as audio/haptics as capability-dependent and failure-safe.
- Design for mouse/keyboard **and** touch where the genre requires it.
- Keep layout responsive and safe-area aware.

## Persistence

Use `GameSettings` for preferences and `GameSave` for progress. Save important actions, autosave appropriately, and respond to lifecycle save/background/close paths. If deterministic continuation matters, save `GameRandom.state`.

## Localization

Use `GameI18n.text(key, fallback)`. Do not hardcode user-visible text in QML when the string belongs in localization data. Test long translations and runtime locale changes.

## Theming

Use `GameTheme` semantic values and aliases. Avoid hardcoded presentation values when an alias exists. Gameplay-semantic colors may remain explicit when they are part of game rules rather than shell styling.

## Performance

Avoid unbounded object creation, high-frequency timers for large simulations, invisible animations, full-model rebuilds and expensive effects on low/mid-range Android devices. Aggregate offline progression in local variables and publish a final state to QML.

## Before publishing

Validate package layout, manifest/schema, QRC aliases, assets, i18n parity, save fields, audio references and version consistency. Then test actual runtime behavior on the platforms you claim to support.

Next: [Host Services](EN-Host-Services), [Developer Lab](EN-Developer-Lab).
