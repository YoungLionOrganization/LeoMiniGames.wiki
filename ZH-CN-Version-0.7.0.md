# v0.7.0 — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

本页详细说明 LeoMiniGames v0.7.0 的 Version 0.7.0。内容同时面向用户、开发者、发布者和维护者，结合实际步骤与准确的运行时和包规则。

**v0.7.0 应用运行时支持此语言。**

v0.7.0 的核心原则是在不破坏受支持旧内容的前提下，让新内容采用 scoped host services、capability negotiation 和显式验证。

在认为修改完成之前，应验证 runtime 行为、resources、本地化、持久化、lifecycle、input、audio 以及相关 desktop/mobile 打包路径。

## 范围与目的

> **简体中文 · v0.7.0 core documentation**

v0.7.0 是以兼容性为优先的 security/SDK 版本：保留受支持的 v0.5/v0.6 RCC，同时引入 scoped services、更强的 trust boundary、更可靠的 persistence 与 modern package negotiation。

## v0.7.0 合约锚点

- **Release focus:** compatibility-first security and SDK upgrade
- **Legacy packages:** preserved through scoped adapters and contained legacy mount support
- **Modern packages:** explicit API/capability negotiation
- **Persistence:** forced lifecycle saves + atomic checked save format
- **Security:** scoped external QML services + authoritative publisher trust
- **Developer tooling:** Developer Lab + diagnostics + session RCC validation

## 权威技术参考

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)

## 相关核心页面

- [架构](ZH-CN-Architecture)
- [信任与安全](ZH-CN-Trust-Security)
- [构建与故障排查](ZH-CN-Build-Troubleshooting)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## 本地化契约摘要

在 v0.7.0 中，受支持的 v0.5/v0.6 RCC 包即使没有 `api_version` 也保持有效；现代包通过 `api_version` 和 `required_capabilities` 协商能力。新 RCC 使用内部前缀 `/`，由 host 挂载到 `qrc:/mods/<id>/`；历史 `/mods/<id>` 布局只有在 namespace 完全限制于包内部时才通过兼容路径接受。外部 QML 在独立 `QQmlEngine` 中通过 game-scoped facade 运行，这会降低权限，但不是进程级 sandbox。持久游戏状态使用 `GameSave`，偏好设置使用 `GameSettings`。Official/Verified/Native-L3 信任不能由 `manifest.json` 自行声明，必须来自权威的 YoungLion trust metadata。Audio 与 haptics 属于可选 capability，失败时必须安全降级。

## 发布与 QA 要求

发布前应验证 QML 解析和资源、`save → disk → reload → restore`、background/foreground 以及重要操作后立即关闭、运行时语言/主题切换、placeholder 一致性、桌面 mouse/keyboard 与移动 touch/safe-area、audio/haptics fallback、RCC namespace 和 trust metadata。CI、静态 validator、simulator 与 cross-build 都是证据，但不能替代真实设备 QA。

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## 实际工作流程

1. Check the application/package version first.
2. Use v0.7.0 behavior when diagnosing v0.7.0 installs.
3. Document later behavior under a new version section/page.
4. Use migration notes when a later release changes an existing contract.

## 精确的 v0.7.0 契约

Version-specific compatibility, security, SDK, build and documentation scope for LeoMiniGames v0.7.0.

- v0.7.0 is a compatibility-first security and SDK upgrade.
- Supported v0.5/v0.6 RCC packages remain valid through negotiation/adapters.
- New packages use explicit API/capability metadata and canonical RCC prefix /.
- Publisher trust is authoritative only from trusted YoungLion boundaries.
- Lifecycle force-save, scoped services, input portability and capability-aware audio are part of the v0.7.0 hardening work.
- Documentation statements on this page must not be silently changed to describe a future incompatible release.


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

- Do not backport future guarantees into the v0.7.0 historical contract.
- Do not remove compatibility notes merely because new packages no longer need them.
- Do not call configured CI lanes physically verified without device evidence.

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

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> API 名称、manifest key、文件格式和 trust semantics 以 repository source 为准。翻译与 source 冲突时，以 source contract 为准。

## 相关页面

[Home](ZH-CN-Home) · [Getting Started](ZH-CN-Getting-Started) · [User Guide](ZH-CN-User-Guide) · [Architecture](ZH-CN-Architecture) · [Content System](ZH-CN-Content-System) · [Developer Guide](ZH-CN-Developer-Guide) · [Package & SDK](ZH-CN-Package-SDK) · [Host Services](ZH-CN-Host-Services) · [Plugin Levels](ZH-CN-Plugin-Levels) · [Theme & Localization](ZH-CN-Theme-Localization) · [Localization](ZH-CN-Localization) · [Save & Lifecycle](ZH-CN-Save-Lifecycle) · [Save System](ZH-CN-Save-System) · [Publisher Trust & Security](ZH-CN-Trust-Security) · [Security Model](ZH-CN-Security-Model) · [Build & Troubleshooting](ZH-CN-Build-Troubleshooting) · [Testing & QA](ZH-CN-Testing-QA) · [Licensing & Publishing](ZH-CN-Licensing-Publishing) · [FAQ](ZH-CN-FAQ) · [Version 0.7.0](ZH-CN-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Version-0.7.0) · [🌐](Languages)
