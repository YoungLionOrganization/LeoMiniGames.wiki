# Content System — 한국어 — LeoMiniGames v0.7.0

> **한국어 · LeoMiniGames v0.7.0 · runtime supported**

이 페이지는 LeoMiniGames v0.7.0의 Content System을 자세히 설명합니다. 사용자, 개발자, 퍼블리셔, 유지보수자를 위한 실전 단계와 정확한 runtime/패키지 규칙을 함께 제공합니다.

**이 언어는 v0.7.0 애플리케이션에서 지원됩니다.**

v0.7.0의 핵심 원칙은 지원되는 legacy 콘텐츠를 깨뜨리지 않으면서 새 콘텐츠에서 scoped host services, capability negotiation, 명시적 검증을 사용하는 것입니다.

변경을 완료하기 전에 runtime 동작, resources, localization, persistence, lifecycle, input, audio 및 관련 desktop/mobile packaging 경로를 검증해야 합니다.

## 범위와 목적

How built-ins, RCC games/mods, themes, Developer RCCs and reviewed Native/L3 components differ in packaging, execution and trust.

<!-- LMG-WIKI-EXPANDED-V3 -->

## 실전 작업 흐름

1. Choose the lowest privilege content type that can implement the game.
2. Use RCC Level 1/2 for normal Qt Quick content.
3. Use host services instead of duplicating theme/save/i18n systems.
4. Request Native/L3 only when native libraries or heavy native simulation are actually required.
5. Package, validate, test and publish through the appropriate trust path.

## 정확한 v0.7.0 계약

How built-ins, RCC games/mods, themes, Developer RCCs and reviewed Native/L3 components differ in packaging, execution and trust.

- Built-in games are host-shipped compiled plugins.
- RCC games/mods are the preferred downloadable sandboxed content format.
- Themes are data-only RCC packages under /theme and must not execute QML/JS/native code.
- Developer RCCs are local/session-only and cannot self-escalate trust.
- Native/L3 is separately reviewed and policy-controlled.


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




## 호환성과 실패 사례

- Plugin level is a trust/capability boundary, not a quality score.
- A theme must not modify gameplay rules.
- A manifest can request capabilities but cannot mint Official/Verified/Native status.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## 릴리스 체크리스트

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
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)
- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)

> API 이름, manifest key, file format, trust semantics의 정규 정의는 repository source입니다. 번역과 source가 충돌하면 source contract가 우선합니다.

## 관련 페이지

[Home](KO-Home) · [Getting Started](KO-Getting-Started) · [User Guide](KO-User-Guide) · [Architecture](KO-Architecture) · [Content System](KO-Content-System) · [Developer Guide](KO-Developer-Guide) · [Package & SDK](KO-Package-SDK) · [Host Services](KO-Host-Services) · [Plugin Levels](KO-Plugin-Levels) · [Theme & Localization](KO-Theme-Localization) · [Localization](KO-Localization) · [Save & Lifecycle](KO-Save-Lifecycle) · [Save System](KO-Save-System) · [Publisher Trust & Security](KO-Trust-Security) · [Security Model](KO-Security-Model) · [Build & Troubleshooting](KO-Build-Troubleshooting) · [Testing & QA](KO-Testing-QA) · [Licensing & Publishing](KO-Licensing-Publishing) · [FAQ](KO-FAQ) · [Version 0.7.0](KO-Version-0.7.0)
