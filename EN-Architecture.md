# Architecture — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

> **English · LeoMiniGames v0.7.0 · runtime supported**

This page documents Architecture for LeoMiniGames v0.7.0. It combines operational guidance with the exact runtime and package rules that developers, publishers and maintainers need.

**This language is supported by the v0.7.0 application runtime.**

The main rule in v0.7.0 is to preserve supported legacy content while moving new content toward scoped host services, capability negotiation and explicit validation.

Before a change is considered complete, validate runtime behavior, resources, localization, persistence, lifecycle, input, audio and the relevant desktop/mobile packaging path.

## Scope and purpose

> **English · v0.7.0 core documentation**

The v0.7.0 architecture separates the shell, Game Host, external QML runtime and scoped host services. Backward compatibility is implemented with adapters and package negotiation rather than restoring unrestricted host access.

## v0.7.0 contract anchors

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## Canonical technical references

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Related core pages

- [Developer Guide](EN-Developer-Guide)
- [Package & SDK](EN-Package-SDK)
- [Trust & Security](EN-Trust-Security)

<!-- LMG-WIKI-EXPANDED-V3 -->

## Practical workflow

1. Package is discovered and metadata is parsed.
2. RCC identity, entry and namespace are validated before activation.
3. The host constructs game-scoped services.
4. External QML engine loads the entry point.
5. Lifecycle/input/audio/save services remain host-controlled.

## Exact v0.7.0 contract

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




## Compatibility and failure cases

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
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> API names, manifest keys, file formats and trust semantics are canonical in the repository source. If a translation conflicts with source, the source contract wins.

## Related pages

[Home](EN-Home) · [Getting Started](EN-Getting-Started) · [User Guide](EN-User-Guide) · [Architecture](EN-Architecture) · [Content System](EN-Content-System) · [Developer Guide](EN-Developer-Guide) · [Package & SDK](EN-Package-SDK) · [Host Services](EN-Host-Services) · [Plugin Levels](EN-Plugin-Levels) · [Theme & Localization](EN-Theme-Localization) · [Localization](EN-Localization) · [Save & Lifecycle](EN-Save-Lifecycle) · [Save System](EN-Save-System) · [Publisher Trust & Security](EN-Trust-Security) · [Security Model](EN-Security-Model) · [Build & Troubleshooting](EN-Build-Troubleshooting) · [Testing & QA](EN-Testing-QA) · [Licensing & Publishing](EN-Licensing-Publishing) · [FAQ](EN-FAQ) · [Version 0.7.0](EN-Version-0.7.0)
