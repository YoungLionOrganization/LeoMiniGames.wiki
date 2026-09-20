# User Guide — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

> **English · LeoMiniGames v0.7.0 · runtime supported**

This page documents User Guide for LeoMiniGames v0.7.0. It combines operational guidance with the exact runtime and package rules that developers, publishers and maintainers need.

**This language is supported by the v0.7.0 application runtime.**

The main rule in v0.7.0 is to preserve supported legacy content while moving new content toward scoped host services, capability negotiation and explicit validation.

Before a change is considered complete, validate runtime behavior, resources, localization, persistence, lifecycle, input, audio and the relevant desktop/mobile packaging path.

## Scope and purpose

> **English · v0.7.0 core documentation**

This guide explains the player-facing model: the Library, installed content, market packages, themes, settings, offline behavior and the distinction between app preferences and durable game state.

## v0.7.0 contract anchors

- **Library:** built-in + installed external content
- **Market:** catalog content is verified before activation
- **Themes:** exactly one active theme; runtime fallback exists
- **Settings:** application/game preferences are separate from gameplay saves
- **Offline:** built-in games and installed packages can work without continuous network access when their own features allow it

## Canonical technical references

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)

## Related core pages

- [Getting Started](EN-Getting-Started)
- [Themes & Localization](EN-Theme-Localization)
- [Save & Lifecycle](EN-Save-Lifecycle)

<!-- LMG-WIKI-EXPANDED-V3 -->

## Practical workflow

1. Select a game from Library and launch it.
2. Use Settings for language, audio and visual preferences.
3. Use Mods/Explore for reviewed external packages.
4. Use Theme Market to install/apply themes.
5. If a package fails, capture diagnostics with game ID/version and platform while removing secrets.

## Exact v0.7.0 contract

Daily use of Library, games, mods, themes, settings, updates, local persistence and diagnostics without exposing internal developer-only concepts unnecessarily.

- Library presents built-in and installed content through a common host.
- Theme Market is separate from game/mod packages; only one active theme is applied at a time.
- Application settings and game progress are different persistence domains.
- Catalog packages are integrity-checked before installation.
- Developer-local RCC mounts are session-oriented and should not replace normal installed content.


### Runtime invariants

| Area | v0.7.0 invariant |
| --- | --- |
| Package compatibility | Supported v0.5/v0.6 RCC packages are not rejected merely for missing v0.7 metadata. |
| Modern package API | `api_version` / `required_capabilities` participate in negotiation; unknown hard requirements produce a readable incompatibility result. |
| RCC mount | Canonical internal prefix `/` is mounted below `qrc:/mods/<id>/`; legacy `/mods/<id>` is compatibility-only and namespace-contained. |
| External QML | Runs in a separate `QQmlEngine` with game-scoped service facades. This is privilege reduction, not a process sandbox. |
| Persistence | `GameSave` handles game state; `GameSettings` handles preferences; lifecycle background/close paths are durability boundaries. |
| Theme / i18n | Games should consume host theme/i18n services. Missing translations use deterministic fallback; theme changes should propagate through bindings. |
| Trust | `official`, `verified`, `native` or `plugin_level` values inside `manifest.json` cannot create authoritative trust. |
| Native/L3 | Separate reviewed path; not automatically allowed by license, manifest or source availability. |
| Optional hardware/backend | Audio/haptics capability failure must be non-fatal. |
| QA | Static validation and CI build success do not equal real-device verification. |




## Compatibility and failure cases

- Removing app settings is not equivalent to deleting game saves.
- An Unverified package is not automatically malicious, but it lacks authoritative publisher verification.
- A CI artifact is not automatically signed/notarized for public distribution.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Release checklist

- [ ] v0.7.0 version scope is stated.
- [ ] Package/runtime identity and entry point are valid.
- [ ] QRC/RCC resources exist at the paths referenced by QML/manifest.
- [ ] User-visible strings use the localization system and placeholders are preserved.
- [ ] Persistent fields have both write and restore paths.
- [ ] Lifecycle/background/close persistence was exercised.
- [ ] Theme aliases and runtime theme switching were checked.
- [ ] Audio/haptics capability failure is safe.
- [ ] Mouse/keyboard and touch/mobile controls were reviewed where applicable.
- [ ] Publisher/trust claims come from authoritative metadata, not local manifest text.
- [ ] Static validator results are not presented as physical-device verification.

## Canonical repository references

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)

> API names, manifest keys, file formats and trust semantics are canonical in the repository source. If a translation conflicts with source, the source contract wins.

## Related pages

[Home](EN-Home) · [Getting Started](EN-Getting-Started) · [User Guide](EN-User-Guide) · [Architecture](EN-Architecture) · [Content System](EN-Content-System) · [Developer Guide](EN-Developer-Guide) · [Package & SDK](EN-Package-SDK) · [Host Services](EN-Host-Services) · [Plugin Levels](EN-Plugin-Levels) · [Theme & Localization](EN-Theme-Localization) · [Localization](EN-Localization) · [Save & Lifecycle](EN-Save-Lifecycle) · [Save System](EN-Save-System) · [Publisher Trust & Security](EN-Trust-Security) · [Security Model](EN-Security-Model) · [Build & Troubleshooting](EN-Build-Troubleshooting) · [Testing & QA](EN-Testing-QA) · [Licensing & Publishing](EN-Licensing-Publishing) · [FAQ](EN-FAQ) · [Version 0.7.0](EN-Version-0.7.0)
