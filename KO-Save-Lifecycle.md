# 저장 및 라이프사이클 — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

이 페이지는 LeoMiniGames v0.7.0의 Save & Lifecycle을 자세히 설명합니다. 사용자, 개발자, 퍼블리셔, 유지보수자를 위한 실전 단계와 정확한 runtime/패키지 규칙을 함께 제공합니다.

**이 언어는 v0.7.0 애플리케이션에서 지원됩니다.**

v0.7.0의 핵심 원칙은 지원되는 legacy 콘텐츠를 깨뜨리지 않으면서 새 콘텐츠에서 scoped host services, capability negotiation, 명시적 검증을 사용하는 것입니다.

변경을 완료하기 전에 runtime 동작, resources, localization, persistence, lifecycle, input, audio 및 관련 desktop/mobile packaging 경로를 검증해야 합니다.

## 범위와 목적

> **한국어 · v0.7.0 core documentation**

게임 상태는 QSettings가 아니라 GameSave로 저장합니다. v0.7은 제한된 CBOR save, SHA-256, atomic write, backup, 순차 migration, lifecycle 경계의 forced save를 사용합니다.

## v0.7.0 계약 기준

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## 정식 기술 레퍼런스

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## 관련 핵심 페이지

- [개발자 가이드](KO-Developer-Guide)
- [신뢰 및 보안](KO-Trust-Security)
- [FAQ](KO-FAQ)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## 현지화된 계약 요약

v0.7.0에서 지원되는 v0.5/v0.6 RCC 패키지는 `api_version`이 없어도 유효하며, modern 패키지는 `api_version`과 `required_capabilities`를 협상합니다. 새 RCC는 내부 prefix `/`를 사용하고 host가 `qrc:/mods/<id>/` 아래에 mount합니다. 역사적인 `/mods/<id>` layout은 namespace가 패키지 내부에 완전히 제한될 때만 호환 경로로 허용됩니다. 외부 QML은 별도의 `QQmlEngine`과 game-scoped facade에서 실행되어 권한을 줄이지만 process sandbox는 아닙니다. 영구 game state는 `GameSave`, preferences는 `GameSettings`를 사용합니다. Official/Verified/Native-L3 trust는 `manifest.json`으로 만들 수 없으며 권위 있는 YoungLion metadata에서 와야 합니다. Audio와 haptics는 optional capability이며 실패 시 안전하게 비활성화되어야 합니다.

## 릴리스 및 QA 요구사항

배포 전 QML parsing/resource, `save → disk → reload → restore`, background/foreground 및 중요한 작업 직후 종료, runtime 언어/테마 변경, placeholder parity, desktop mouse/keyboard와 mobile touch/safe-area, audio/haptics fallback, RCC namespace와 trust metadata를 검증해야 합니다. CI, static validator, simulator, cross-build는 증거이지만 실제 기기 QA를 대체하지 않습니다.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## 실전 작업 흐름

1. List every persistent field.
2. Write through GameSave and test disk reload.
3. Register migrations before loading older save versions.
4. Force save after important transactions and lifecycle boundaries.
5. For offline progress, compute with local variables then apply the result to UI once.

## 정확한 v0.7.0 계약

Durable state across autosave, important actions, background/foreground, close/unload and offline progression without mixing settings and save data.

- Settings and gameplay state are intentionally separate domains.
- GameSave uses atomic primary writes and backup recovery.
- Background/close/quit are durability boundaries and use forced-save paths.
- Schema migrations must be explicit and ordered.
- Offline progression should calculate elapsed real time in batches rather than thousands of QML property updates.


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

- A recent autosave optimization must not skip a just-completed transaction.
- Do not store nested mutable progress only in QSettings.
- Do not silently relabel an old save when a required migration is missing.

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

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

> API 이름, manifest key, file format, trust semantics의 정규 정의는 repository source입니다. 번역과 source가 충돌하면 source contract가 우선합니다.

## 관련 페이지

[Home](KO-Home) · [Getting Started](KO-Getting-Started) · [User Guide](KO-User-Guide) · [Architecture](KO-Architecture) · [Content System](KO-Content-System) · [Developer Guide](KO-Developer-Guide) · [Package & SDK](KO-Package-SDK) · [Host Services](KO-Host-Services) · [Plugin Levels](KO-Plugin-Levels) · [Theme & Localization](KO-Theme-Localization) · [Localization](KO-Localization) · [Save & Lifecycle](KO-Save-Lifecycle) · [Save System](KO-Save-System) · [Publisher Trust & Security](KO-Trust-Security) · [Security Model](KO-Security-Model) · [Build & Troubleshooting](KO-Build-Troubleshooting) · [Testing & QA](KO-Testing-QA) · [Licensing & Publishing](KO-Licensing-Publishing) · [FAQ](KO-FAQ) · [Version 0.7.0](KO-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Save-Lifecycle) · [🌐](Languages)
