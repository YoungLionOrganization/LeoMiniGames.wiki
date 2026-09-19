# Security Model — 简体中文 — LeoMiniGames v0.7.0

> **简体中文 · LeoMiniGames v0.7.0 · runtime supported**

本页详细说明 LeoMiniGames v0.7.0 的 Security Model。内容同时面向用户、开发者、发布者和维护者，结合实际步骤与准确的运行时和包规则。

**v0.7.0 应用运行时支持此语言。**

v0.7.0 的核心原则是在不破坏受支持旧内容的前提下，让新内容采用 scoped host services、capability negotiation 和显式验证。

在认为修改完成之前，应验证 runtime 行为、resources、本地化、持久化、lifecycle、input、audio 以及相关 desktop/mobile 打包路径。

## 范围与目的

Detailed threat boundaries for RCC namespaces, external QML, network, native plugins, save/state, audio and diagnostics.

<!-- LMG-WIKI-EXPANDED-V3 -->

## 实际工作流程

1. Identify the trust boundary being crossed.
2. Validate untrusted metadata before using it for paths, URLs or authority.
3. Keep host-global mutation behind scoped facades.
4. Fail closed for malformed identity, namespace or save metadata.
5. Redact secrets from diagnostics/security reports.

## 精确的 v0.7.0 契约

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




## 兼容性与失败情况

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

## 发布检查清单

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

> API 名称、manifest key、文件格式和 trust semantics 以 repository source 为准。翻译与 source 冲突时，以 source contract 为准。

## 相关页面

[Home](ZH-CN-Home) · [Getting Started](ZH-CN-Getting-Started) · [User Guide](ZH-CN-User-Guide) · [Architecture](ZH-CN-Architecture) · [Content System](ZH-CN-Content-System) · [Developer Guide](ZH-CN-Developer-Guide) · [Package & SDK](ZH-CN-Package-SDK) · [Host Services](ZH-CN-Host-Services) · [Plugin Levels](ZH-CN-Plugin-Levels) · [Theme & Localization](ZH-CN-Theme-Localization) · [Localization](ZH-CN-Localization) · [Save & Lifecycle](ZH-CN-Save-Lifecycle) · [Save System](ZH-CN-Save-System) · [Publisher Trust & Security](ZH-CN-Trust-Security) · [Security Model](ZH-CN-Security-Model) · [Build & Troubleshooting](ZH-CN-Build-Troubleshooting) · [Testing & QA](ZH-CN-Testing-QA) · [Licensing & Publishing](ZH-CN-Licensing-Publishing) · [FAQ](ZH-CN-FAQ) · [Version 0.7.0](ZH-CN-Version-0.7.0)
