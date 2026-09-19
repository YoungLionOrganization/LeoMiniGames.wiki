# 信任与安全 — LeoMiniGames v0.7.0

> **简体中文 · LeoMiniGames v0.7.0 · runtime supported**

本页详细说明 LeoMiniGames v0.7.0 的 Publisher Trust & Security。内容同时面向用户、开发者、发布者和维护者，结合实际步骤与准确的运行时和包规则。

**v0.7.0 应用运行时支持此语言。**

v0.7.0 的核心原则是在不破坏受支持旧内容的前提下，让新内容采用 scoped host services、capability negotiation 和显式验证。

在认为修改完成之前，应验证 runtime 行为、resources、本地化、持久化、lifecycle、input、audio 以及相关 desktop/mobile 打包路径。

## 范围与目的

> **简体中文 · v0.7.0 core documentation**

外部 RCC content 在验证前视为不可信。Host 验证 namespace、capabilities 与 publisher trust；Native/L3 保持为独立的高信任路径。

## v0.7.0 合约锚点

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## 权威技术参考

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## 相关核心页面

- [架构](ZH-CN-Architecture)
- [包与 SDK](ZH-CN-Package-SDK)
- [构建与故障排查](ZH-CN-Build-Troubleshooting)

<!-- LMG-WIKI-EXPANDED-V3 -->

## 实际工作流程

1. Validate package structure and SHA-256.
2. Resolve publisher trust only from the canonical trusted boundary.
3. Create scoped services and external engine.
4. Deny undeclared modern network access.
5. Record diagnostics without leaking tokens or private save data.

## 精确的 v0.7.0 契约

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




## 兼容性与失败情况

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
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

> API 名称、manifest key、文件格式和 trust semantics 以 repository source 为准。翻译与 source 冲突时，以 source contract 为准。

## 相关页面

[Home](ZH-CN-Home) · [Getting Started](ZH-CN-Getting-Started) · [User Guide](ZH-CN-User-Guide) · [Architecture](ZH-CN-Architecture) · [Content System](ZH-CN-Content-System) · [Developer Guide](ZH-CN-Developer-Guide) · [Package & SDK](ZH-CN-Package-SDK) · [Host Services](ZH-CN-Host-Services) · [Plugin Levels](ZH-CN-Plugin-Levels) · [Theme & Localization](ZH-CN-Theme-Localization) · [Localization](ZH-CN-Localization) · [Save & Lifecycle](ZH-CN-Save-Lifecycle) · [Save System](ZH-CN-Save-System) · [Publisher Trust & Security](ZH-CN-Trust-Security) · [Security Model](ZH-CN-Security-Model) · [Build & Troubleshooting](ZH-CN-Build-Troubleshooting) · [Testing & QA](ZH-CN-Testing-QA) · [Licensing & Publishing](ZH-CN-Licensing-Publishing) · [FAQ](ZH-CN-FAQ) · [Version 0.7.0](ZH-CN-Version-0.7.0)
