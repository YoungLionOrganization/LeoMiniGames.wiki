# Architecture — LeoMiniGames v0.7.0

> **Français · LeoMiniGames v0.7.0 · runtime supported**

Cette page documente en détail Architecture pour LeoMiniGames v0.7.0. Elle combine les étapes pratiques pour utilisateurs, développeurs, éditeurs et mainteneurs avec les règles exactes d’exécution et de paquet.

**Cette langue est prise en charge par l’application v0.7.0.**

La règle centrale de v0.7.0 est de préserver le contenu hérité pris en charge tout en orientant le nouveau contenu vers des services hôte limités, la négociation de capacités et une validation explicite.

Avant qu’une modification soit considérée comme terminée, il faut vérifier le comportement runtime, les ressources, la localisation, la persistance, le cycle de vie, les entrées, l’audio et l’empaquetage desktop/mobile.

## Portée et objectif

> **Français · v0.7.0 core documentation**

L’architecture v0.7.0 sépare le shell, Game Host, le runtime QML externe et les services du host limités au jeu. La compatibilité repose sur des adaptateurs et la négociation plutôt que sur un accès host illimité.

## Points contractuels v0.7.0

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Références techniques canoniques

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Pages principales associées

- [Guide développeur](FR-Developer-Guide)
- [Paquets et SDK](FR-Package-SDK)
- [Confiance et sécurité](FR-Trust-Security)

<!-- LMG-WIKI-EXPANDED-V3 -->

## Flux de travail pratique

1. Package is discovered and metadata is parsed.
2. RCC identity, entry and namespace are validated before activation.
3. The host constructs game-scoped services.
4. External QML engine loads the entry point.
5. Lifecycle/input/audio/save services remain host-controlled.

## Contrat exact v0.7.0

Separation of shell, Game Host, external QML engine, scoped game services, package management and trust boundaries.

- The shell owns UI, package installation, trusted metadata and global settings.
- External QML executes in a separate QQmlEngine and receives game-scoped facades.
- Modern packages negotiate API/capabilities; legacy v0.5/v0.6 packages use compatibility adapters.
- RCC resources are mounted under qrc:/mods/<id>/.
- Themes are data-driven packages and do not become game plugins.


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

- A separate QQmlEngine reduces privilege but is not a process sandbox.
- Backward compatibility must not restore raw host-global privilege.
- Self-declared manifest trust must never become authoritative publisher trust.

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
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> Les noms d’API, clés de manifeste, formats de fichier et règles de confiance sont canoniques dans le code source du dépôt. En cas de conflit, le contrat source prévaut.

## Pages associées

[Home](FR-Home) · [Getting Started](FR-Getting-Started) · [User Guide](FR-User-Guide) · [Architecture](FR-Architecture) · [Content System](FR-Content-System) · [Developer Guide](FR-Developer-Guide) · [Package & SDK](FR-Package-SDK) · [Host Services](FR-Host-Services) · [Plugin Levels](FR-Plugin-Levels) · [Theme & Localization](FR-Theme-Localization) · [Localization](FR-Localization) · [Save & Lifecycle](FR-Save-Lifecycle) · [Save System](FR-Save-System) · [Publisher Trust & Security](FR-Trust-Security) · [Security Model](FR-Security-Model) · [Build & Troubleshooting](FR-Build-Troubleshooting) · [Testing & QA](FR-Testing-QA) · [Licensing & Publishing](FR-Licensing-Publishing) · [FAQ](FR-FAQ) · [Version 0.7.0](FR-Version-0.7.0)
