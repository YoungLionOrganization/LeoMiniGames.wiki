# Plugin Levels — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

> **English · LeoMiniGames v0.7.0 · runtime supported**

This page documents Plugin Levels for LeoMiniGames v0.7.0. It combines operational guidance with the exact runtime and package rules that developers, publishers and maintainers need.

**This language is supported by the v0.7.0 application runtime.**

The main rule in v0.7.0 is to preserve supported legacy content while moving new content toward scoped host services, capability negotiation and explicit validation.

Before a change is considered complete, validate runtime behavior, resources, localization, persistence, lifecycle, input, audio and the relevant desktop/mobile packaging path.

## Scope and purpose

Plugin level is a **capability and trust boundary**, not a quality score.

## Level 1 — legacy/basic RCC

Level 1 is QML/JavaScript content using the basic RCC contract. It is appropriate for self-contained 2D games and older packages that do not need the full modern host-service surface. It does not get arbitrary native code or host internals.

## Level 2 — modern RCC

Level 2 remains sandboxed/scoped RCC QML/JavaScript, but can use services such as `GameSave`, `GameSettings`, `GameInput`, `Viewport`, `GameAudio`, `Haptics`, `GameI18n`, `GameStats`, `Achievements`, `Lifecycle`, `GameTheme`, `GameRandom`, `GameClock` and `GameEvents`.

This is the preferred target for most downloadable LeoMiniGames content: match-3, tower defense, deck builders, roguelites, turn-based RPGs, management/idle games, visual novels, rhythm games and moderate 2D simulation.

## Level 3 — reviewed Native

Native/L3 is a separately reviewed C++/Qt extension path. A package manifest can describe a requested level, but cannot grant itself Native/L3 authority. The loader requires trusted review metadata and integrity checks. Dynamic native plugin loading is disabled on Android and iOS in the current v0.7.0 boundary.

Level 3 still does not mean unrestricted OS/process/filesystem access. Higher-risk capabilities remain policy-controlled.

## Source reference

See [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md) and [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md).

<!-- LMG-WIKI-EXPANDED-V3 -->

## Practical workflow

1. Start at Level 1/2 unless a concrete native requirement exists.
2. Profile the actual bottleneck before requesting higher privilege.
3. Use data-driven/chunked architecture for larger Level 2 games.
4. For Level 3, prepare dependency, ABI, hash and review evidence.

## Exact v0.7.0 contract

Practical capability scope for Level 1 legacy/basic RCC, Level 2 modern RCC and reviewed Level 3 native extensions.

- Level 1 fits small self-contained QML/JS games and does not get arbitrary native code.
- Level 2 remains RCC/QML/JS but uses modern LeoMiniGames services.
- Match-3, tower defense, deck builders, roguelites, visual novels and management games fit Level 2 well.
- Large heavy simulation or native libraries may justify Level 3 after review.
- Level 3 still does not mean unrestricted OS/process/filesystem access.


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

- Do not use Level 3 as a marketing badge.
- Do not infer trust from source availability or license choice.
- Do not claim arbitrary native access even for reviewed packages.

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

- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

> API names, manifest keys, file formats and trust semantics are canonical in the repository source. If a translation conflicts with source, the source contract wins.

## Related pages

[Home](EN-Home) · [Getting Started](EN-Getting-Started) · [User Guide](EN-User-Guide) · [Architecture](EN-Architecture) · [Content System](EN-Content-System) · [Developer Guide](EN-Developer-Guide) · [Package & SDK](EN-Package-SDK) · [Host Services](EN-Host-Services) · [Plugin Levels](EN-Plugin-Levels) · [Theme & Localization](EN-Theme-Localization) · [Localization](EN-Localization) · [Save & Lifecycle](EN-Save-Lifecycle) · [Save System](EN-Save-System) · [Publisher Trust & Security](EN-Trust-Security) · [Security Model](EN-Security-Model) · [Build & Troubleshooting](EN-Build-Troubleshooting) · [Testing & QA](EN-Testing-QA) · [Licensing & Publishing](EN-Licensing-Publishing) · [FAQ](EN-FAQ) · [Version 0.7.0](EN-Version-0.7.0)
