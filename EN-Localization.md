# Localization — English — LeoMiniGames v0.7.0

> **English · LeoMiniGames v0.7.0 · runtime supported**

This page documents Localization for LeoMiniGames v0.7.0. It combines operational guidance with the exact runtime and package rules that developers, publishers and maintainers need.

**This language is supported by the v0.7.0 application runtime.**

The main rule in v0.7.0 is to preserve supported legacy content while moving new content toward scoped host services, capability negotiation and explicit validation.

Before a change is considered complete, validate runtime behavior, resources, localization, persistence, lifecycle, input, audio and the relevant desktop/mobile packaging path.

## Scope and purpose

<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Localization -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Localization and wiki language model

## Runtime localization

`GameI18n` normalizes locale values and uses deterministic fallback:

```text
requested locale
→ base language
→ package default locale
→ English
→ explicit fallback/key
```

Runtime language changes should propagate when games use the host service correctly.

## Application locale files

The current v0.7.0 repository contains 23 locale files:

`ar, az, de, el, en, es, fa, fr, hi, id, it, ja, ko, nl, pl, pt, ru, sv, tr, uk, vi, zh_cn, zh_tw`.

Coverage is not identical across every string. Validators should report missing keys rather than filling them with fake translated text.

## Package rules

- keep user-visible strings in localization resources;
- keep placeholders such as `%1` consistent;
- test long strings and wrapping;
- test CJK, Cyrillic and RTL where relevant;
- do not assume `GameI18n` is initialized before every QML binding unless the host contract guarantees it;
- provide a real fallback string for critical UI.

## Wiki localization

The wiki deliberately does **not** mirror the application locale files one-for-one at full coverage. English is canonical. Page filenames use stable IDs:

```text
EN-Architecture.md
TR-Architecture.md
AZ-Architecture.md
```

The heading may be translated; the page ID is not. Missing translations link to English. This allows new languages to be added without rebuilding the entire navigation system.

Use `tools/add_language.py` to scaffold a new language and `tools/validate_wiki.py` to verify links and language registry consistency.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Practical workflow

1. Choose a canonical source string/key.
2. Add the locale file with the correct code.
3. Run i18n validation for JSON, parity and placeholders.
4. Test runtime switching without restart.
5. Test narrow mobile width, desktop scaling and fallback for intentionally missing strings.

## Exact v0.7.0 contract

Locale files, key parity, placeholders, fallback behavior, runtime switching and the policy for adding a new application language.

- Host locale JSON lives under resources/i18n; package locale JSON lives inside the package i18n directory.
- User-visible text should not be hardcoded in QML when it belongs to GameI18n.
- Placeholder count/order must remain compatible.
- New languages require key parity, font coverage, layout testing and preferably native review.
- RTL languages require directionality and mixed-script testing.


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


```text
requested locale
  -> language base
  -> plugin default locale
  -> English
  -> explicit fallback / key
```


## Compatibility and failure cases

- A file existing does not prove translation completeness.
- Do not translate identifiers used as program keys.
- CJK and RTL require rendering/layout checks beyond JSON validation.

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
- [`resources/i18n`](https://github.com/YoungLionOrganization/LeoMiniGames/tree/main/resources/i18n)

> API names, manifest keys, file formats and trust semantics are canonical in the repository source. If a translation conflicts with source, the source contract wins.

## Related pages

[Home](EN-Home) · [Getting Started](EN-Getting-Started) · [User Guide](EN-User-Guide) · [Architecture](EN-Architecture) · [Content System](EN-Content-System) · [Developer Guide](EN-Developer-Guide) · [Package & SDK](EN-Package-SDK) · [Host Services](EN-Host-Services) · [Plugin Levels](EN-Plugin-Levels) · [Theme & Localization](EN-Theme-Localization) · [Localization](EN-Localization) · [Save & Lifecycle](EN-Save-Lifecycle) · [Save System](EN-Save-System) · [Publisher Trust & Security](EN-Trust-Security) · [Security Model](EN-Security-Model) · [Build & Troubleshooting](EN-Build-Troubleshooting) · [Testing & QA](EN-Testing-QA) · [Licensing & Publishing](EN-Licensing-Publishing) · [FAQ](EN-FAQ) · [Version 0.7.0](EN-Version-0.7.0)
