# 신뢰 및 보안 — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

이 페이지는 LeoMiniGames v0.7.0의 Publisher Trust & Security을 자세히 설명합니다. 사용자, 개발자, 퍼블리셔, 유지보수자를 위한 실전 단계와 정확한 runtime/패키지 규칙을 함께 제공합니다.

**이 언어는 v0.7.0 애플리케이션에서 지원됩니다.**

v0.7.0의 핵심 원칙은 지원되는 legacy 콘텐츠를 깨뜨리지 않으면서 새 콘텐츠에서 scoped host services, capability negotiation, 명시적 검증을 사용하는 것입니다.

변경을 완료하기 전에 runtime 동작, resources, localization, persistence, lifecycle, input, audio 및 관련 desktop/mobile packaging 경로를 검증해야 합니다.

## 범위와 목적

> **한국어 · v0.7.0 core documentation**

외부 RCC content는 검증 전까지 신뢰하지 않습니다. Host는 namespace, capabilities, publisher trust를 검증하고 Native/L3는 별도의 고신뢰 경로로 유지합니다.

## v0.7.0 계약 기준

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## 정식 기술 레퍼런스

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## 관련 핵심 페이지

- [아키텍처](KO-Architecture)
- [패키지 및 SDK](KO-Package-SDK)
- [빌드 및 문제 해결](KO-Build-Troubleshooting)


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

1. Validate package structure and SHA-256.
2. Resolve publisher trust only from the canonical trusted boundary.
3. Create scoped services and external engine.
4. Deny undeclared modern network access.
5. Record diagnostics without leaking tokens or private save data.

## 정확한 v0.7.0 계약

Publisher badges, catalog authority, external-content trust, Developer Mode restrictions and Native/L3 authorization boundaries.

- External RCC QML/JS is treated as untrusted application content.
- Official/Verified/Native trust comes only from authoritative YoungLion trust metadata, not manifest claims.
- Custom catalogs cannot mint YoungLion Official/Verified/Native-L3 badges.
- Developer-local RCCs are session-only and cannot escalate to Native/L3.
- Native loading is separately reviewed/hash-gated and disabled dynamically on Android/iOS.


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

- A green/gold badge is a trust property, not a package preference.
- Separate QQmlEngine is not full hostile-code containment.
- Never persist raw developer credentials merely for convenience.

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

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

> API 이름, manifest key, file format, trust semantics의 정규 정의는 repository source입니다. 번역과 source가 충돌하면 source contract가 우선합니다.

## 관련 페이지

[Home](KO-Home) · [Getting Started](KO-Getting-Started) · [User Guide](KO-User-Guide) · [Architecture](KO-Architecture) · [Content System](KO-Content-System) · [Developer Guide](KO-Developer-Guide) · [Package & SDK](KO-Package-SDK) · [Host Services](KO-Host-Services) · [Plugin Levels](KO-Plugin-Levels) · [Theme & Localization](KO-Theme-Localization) · [Localization](KO-Localization) · [Save & Lifecycle](KO-Save-Lifecycle) · [Save System](KO-Save-System) · [Publisher Trust & Security](KO-Trust-Security) · [Security Model](KO-Security-Model) · [Build & Troubleshooting](KO-Build-Troubleshooting) · [Testing & QA](KO-Testing-QA) · [Licensing & Publishing](KO-Licensing-Publishing) · [FAQ](KO-FAQ) · [Version 0.7.0](KO-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Trust-Security) · [🌐](Languages)
