# Security Model — 繁體中文 — LeoMiniGames v0.7.0

> **繁體中文 · LeoMiniGames v0.7.0 · runtime supported**

本頁詳細說明 LeoMiniGames v0.7.0 的 Security Model。內容同時面向使用者、開發者、發佈者與維護者，結合實際步驟與精確的執行階段與套件規則。

**v0.7.0 應用執行階段支援此語言。**

v0.7.0 的核心原則是在不破壞受支援舊內容的前提下，讓新內容採用 scoped host services、capability negotiation 與明確驗證。

在認為修改完成之前，應驗證 runtime 行為、resources、本地化、持久化、lifecycle、input、audio 以及相關 desktop/mobile 打包路徑。

## 範圍與目的

Detailed threat boundaries for RCC namespaces, external QML, network, native plugins, save/state, audio and diagnostics.

<!-- LMG-WIKI-EXPANDED-V3 -->

## 實際工作流程

1. Identify the trust boundary being crossed.
2. Validate untrusted metadata before using it for paths, URLs or authority.
3. Keep host-global mutation behind scoped facades.
4. Fail closed for malformed identity, namespace or save metadata.
5. Redact secrets from diagnostics/security reports.

## 精確的 v0.7.0 契約

Detailed threat boundaries for RCC namespaces, external QML, network, native plugins, save/state, audio and diagnostics.

- RCC ID, entry path, namespace, size and integrity are checked before mount.
- Modern external network access requires declared network/network.https capability.
- Legacy network behavior is retained only for installed legacy packages as a compatibility concession.
- Audio is package-scoped; arbitrary filesystem/network audio is not part of the external API.
- Save/stat/achievement storage is bounded to reduce disk/memory abuse.
- Native trust snapshots and libraries are size/hash constrained.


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




## 相容性與失敗情況

- Compatibility must not become privilege escalation.
- Do not describe a local trust snapshot as a remote cryptographic publisher signature.
- Do not claim process-level sandboxing where only engine-level isolation exists.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## 發佈檢查清單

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
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> API 名稱、manifest key、檔案格式與 trust semantics 以 repository source 為準。翻譯與 source 衝突時，以 source contract 為準。

## 相關頁面

[Home](ZH-TW-Home) · [Getting Started](ZH-TW-Getting-Started) · [User Guide](ZH-TW-User-Guide) · [Architecture](ZH-TW-Architecture) · [Content System](ZH-TW-Content-System) · [Developer Guide](ZH-TW-Developer-Guide) · [Package & SDK](ZH-TW-Package-SDK) · [Host Services](ZH-TW-Host-Services) · [Plugin Levels](ZH-TW-Plugin-Levels) · [Theme & Localization](ZH-TW-Theme-Localization) · [Localization](ZH-TW-Localization) · [Save & Lifecycle](ZH-TW-Save-Lifecycle) · [Save System](ZH-TW-Save-System) · [Publisher Trust & Security](ZH-TW-Trust-Security) · [Security Model](ZH-TW-Security-Model) · [Build & Troubleshooting](ZH-TW-Build-Troubleshooting) · [Testing & QA](ZH-TW-Testing-QA) · [Licensing & Publishing](ZH-TW-Licensing-Publishing) · [FAQ](ZH-TW-FAQ) · [Version 0.7.0](ZH-TW-Version-0.7.0)
