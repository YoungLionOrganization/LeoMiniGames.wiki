# 用户指南 — LeoMiniGames v0.7.0

> **简体中文 · LeoMiniGames v0.7.0 · runtime supported**

本页详细说明 LeoMiniGames v0.7.0 的 User Guide。内容同时面向用户、开发者、发布者和维护者，结合实际步骤与准确的运行时和包规则。

**v0.7.0 应用运行时支持此语言。**

v0.7.0 的核心原则是在不破坏受支持旧内容的前提下，让新内容采用 scoped host services、capability negotiation 和显式验证。

在认为修改完成之前，应验证 runtime 行为、resources、本地化、持久化、lifecycle、input、audio 以及相关 desktop/mobile 打包路径。

## 范围与目的

> **简体中文 · v0.7.0 core documentation**

本指南说明 Library、已安装内容、market 包、主题、设置和离线行为，并区分应用偏好设置与持久化游戏状态。

## v0.7.0 合约锚点

- **Library:** built-in + installed external content
- **Market:** catalog content is verified before activation
- **Themes:** exactly one active theme; runtime fallback exists
- **Settings:** application/game preferences are separate from gameplay saves
- **Offline:** built-in games and installed packages can work without continuous network access when their own features allow it

## 权威技术参考

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)

## 相关核心页面

- [快速开始](ZH-CN-Getting-Started)
- [主题与本地化](ZH-CN-Theme-Localization)
- [存档与生命周期](ZH-CN-Save-Lifecycle)

<!-- LMG-WIKI-EXPANDED-V3 -->

## 实际工作流程

1. Select a game from Library and launch it.
2. Use Settings for language, audio and visual preferences.
3. Use Mods/Explore for reviewed external packages.
4. Use Theme Market to install/apply themes.
5. If a package fails, capture diagnostics with game ID/version and platform while removing secrets.

## 精确的 v0.7.0 契约

Daily use of Library, games, mods, themes, settings, updates, local persistence and diagnostics without exposing internal developer-only concepts unnecessarily.

- Library presents built-in and installed content through a common host.
- Theme Market is separate from game/mod packages; only one active theme is applied at a time.
- Application settings and game progress are different persistence domains.
- Catalog packages are integrity-checked before installation.
- Developer-local RCC mounts are session-oriented and should not replace normal installed content.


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

- Removing app settings is not equivalent to deleting game saves.
- An Unverified package is not automatically malicious, but it lacks authoritative publisher verification.
- A CI artifact is not automatically signed/notarized for public distribution.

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

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)

> API 名称、manifest key、文件格式和 trust semantics 以 repository source 为准。翻译与 source 冲突时，以 source contract 为准。

## 相关页面

[Home](ZH-CN-Home) · [Getting Started](ZH-CN-Getting-Started) · [User Guide](ZH-CN-User-Guide) · [Architecture](ZH-CN-Architecture) · [Content System](ZH-CN-Content-System) · [Developer Guide](ZH-CN-Developer-Guide) · [Package & SDK](ZH-CN-Package-SDK) · [Host Services](ZH-CN-Host-Services) · [Plugin Levels](ZH-CN-Plugin-Levels) · [Theme & Localization](ZH-CN-Theme-Localization) · [Localization](ZH-CN-Localization) · [Save & Lifecycle](ZH-CN-Save-Lifecycle) · [Save System](ZH-CN-Save-System) · [Publisher Trust & Security](ZH-CN-Trust-Security) · [Security Model](ZH-CN-Security-Model) · [Build & Troubleshooting](ZH-CN-Build-Troubleshooting) · [Testing & QA](ZH-CN-Testing-QA) · [Licensing & Publishing](ZH-CN-Licensing-Publishing) · [FAQ](ZH-CN-FAQ) · [Version 0.7.0](ZH-CN-Version-0.7.0)
