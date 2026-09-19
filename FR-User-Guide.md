# Guide utilisateur — LeoMiniGames v0.7.0

> **Français · LeoMiniGames v0.7.0 · runtime supported**

Cette page documente en détail User Guide pour LeoMiniGames v0.7.0. Elle combine les étapes pratiques pour utilisateurs, développeurs, éditeurs et mainteneurs avec les règles exactes d’exécution et de paquet.

**Cette langue est prise en charge par l’application v0.7.0.**

La règle centrale de v0.7.0 est de préserver le contenu hérité pris en charge tout en orientant le nouveau contenu vers des services hôte limités, la négociation de capacités et une validation explicite.

Avant qu’une modification soit considérée comme terminée, il faut vérifier le comportement runtime, les ressources, la localisation, la persistance, le cycle de vie, les entrées, l’audio et l’empaquetage desktop/mobile.

## Portée et objectif

> **Français · v0.7.0 core documentation**

Ce guide présente la bibliothèque, le contenu installé, les paquets du marché, les thèmes, les réglages et le fonctionnement hors ligne, tout en séparant préférences de l’application et état persistant du jeu.

## Points contractuels v0.7.0

- **Library:** built-in + installed external content
- **Market:** catalog content is verified before activation
- **Themes:** exactly one active theme; runtime fallback exists
- **Settings:** application/game preferences are separate from gameplay saves
- **Offline:** built-in games and installed packages can work without continuous network access when their own features allow it

## Références techniques canoniques

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)

## Pages principales associées

- [Bien démarrer](FR-Getting-Started)
- [Thèmes et localisation](FR-Theme-Localization)
- [Sauvegarde et cycle de vie](FR-Save-Lifecycle)

<!-- LMG-WIKI-EXPANDED-V3 -->

## Flux de travail pratique

1. Select a game from Library and launch it.
2. Use Settings for language, audio and visual preferences.
3. Use Mods/Explore for reviewed external packages.
4. Use Theme Market to install/apply themes.
5. If a package fails, capture diagnostics with game ID/version and platform while removing secrets.

## Contrat exact v0.7.0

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




## Compatibilité et cas d’échec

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

## Liste de contrôle de publication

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

> Les noms d’API, clés de manifeste, formats de fichier et règles de confiance sont canoniques dans le code source du dépôt. En cas de conflit, le contrat source prévaut.

## Pages associées

[Home](FR-Home) · [Getting Started](FR-Getting-Started) · [User Guide](FR-User-Guide) · [Architecture](FR-Architecture) · [Content System](FR-Content-System) · [Developer Guide](FR-Developer-Guide) · [Package & SDK](FR-Package-SDK) · [Host Services](FR-Host-Services) · [Plugin Levels](FR-Plugin-Levels) · [Theme & Localization](FR-Theme-Localization) · [Localization](FR-Localization) · [Save & Lifecycle](FR-Save-Lifecycle) · [Save System](FR-Save-System) · [Publisher Trust & Security](FR-Trust-Security) · [Security Model](FR-Security-Model) · [Build & Troubleshooting](FR-Build-Troubleshooting) · [Testing & QA](FR-Testing-QA) · [Licensing & Publishing](FR-Licensing-Publishing) · [FAQ](FR-FAQ) · [Version 0.7.0](FR-Version-0.7.0)
