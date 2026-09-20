# 常見問題 — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

本頁詳細說明 LeoMiniGames v0.7.0 的 FAQ。內容同時面向使用者、開發者、發佈者與維護者，結合實際步驟與精確的執行階段與套件規則。

**v0.7.0 應用執行階段支援此語言。**

v0.7.0 的核心原則是在不破壞受支援舊內容的前提下，讓新內容採用 scoped host services、capability negotiation 與明確驗證。

在認為修改完成之前，應驗證 runtime 行為、resources、本地化、持久化、lifecycle、input、audio 以及相關 desktop/mobile 打包路徑。

## 範圍與目的

> **繁體中文 · v0.7.0 core documentation**

本 FAQ 彙整 v0.7.0 常見的 compatibility、save、theme、trust、audio、package 與 validation 問題。

## v0.7.0 契約錨點

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## 權威技術參考

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## 相關核心頁面

- [使用者指南](ZH-TW-User-Guide)
- [開發者指南](ZH-TW-Developer-Guide)
- [建置與疑難排解](ZH-TW-Build-Troubleshooting)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## 本地化契約摘要

在 v0.7.0 中，受支援的 v0.5/v0.6 RCC 套件即使沒有 `api_version` 仍保持有效；現代套件透過 `api_version` 與 `required_capabilities` 協商能力。新 RCC 使用內部前綴 `/`，由 host 掛載到 `qrc:/mods/<id>/`；歷史 `/mods/<id>` 版面只有在 namespace 完全限制於套件內時才透過相容路徑接受。外部 QML 在獨立 `QQmlEngine` 中透過 game-scoped facade 執行，這可降低權限，但不是程序級 sandbox。持久遊戲狀態使用 `GameSave`，偏好設定使用 `GameSettings`。Official/Verified/Native-L3 信任不能由 `manifest.json` 自行宣告，必須來自權威 YoungLion trust metadata。Audio 與 haptics 為可選 capability，失敗時必須安全降級。

## 發佈與 QA 要求

發佈前應驗證 QML 解析與資源、`save → disk → reload → restore`、background/foreground 及重要操作後立即關閉、執行期語言/主題切換、placeholder 一致性、桌面 mouse/keyboard 與行動 touch/safe-area、audio/haptics fallback、RCC namespace 與 trust metadata。CI、靜態 validator、simulator 與 cross-build 都是證據，但不能取代真實裝置 QA。

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## 實際工作流程

1. Start with the localized answer.
2. Open the linked detailed page for implementation.
3. For exact identifiers or security semantics, consult the canonical source reference.
4. If behavior differs at runtime, capture version/platform/package diagnostics and report the reproducible case.

## 精確的 v0.7.0 契約

Short answers to recurring questions about packages, levels, save/settings, themes, languages, publisher trust, platform support and releases.

- rcc-v1 remains the normal package format.
- Missing api_version identifies supported legacy behavior rather than automatic rejection.
- GameSave is for gameplay state; GameSettings is for preferences.
- Level 2 is sufficient for many substantial 2D games.
- Themes cannot execute code or alter gameplay rules.
- Manifest claims cannot self-grant Official/Verified/Native trust.
- CI coverage is not the same as real-device verification.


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

- Do not rely on outdated screenshots or old private APIs.
- Do not treat a documentation translation as a license or security authorization.
- Do not assume every future language listed in the wiki ships in v0.7.0.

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

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)

> API 名稱、manifest key、檔案格式與 trust semantics 以 repository source 為準。翻譯與 source 衝突時，以 source contract 為準。

## 相關頁面

[Home](ZH-TW-Home) · [Getting Started](ZH-TW-Getting-Started) · [User Guide](ZH-TW-User-Guide) · [Architecture](ZH-TW-Architecture) · [Content System](ZH-TW-Content-System) · [Developer Guide](ZH-TW-Developer-Guide) · [Package & SDK](ZH-TW-Package-SDK) · [Host Services](ZH-TW-Host-Services) · [Plugin Levels](ZH-TW-Plugin-Levels) · [Theme & Localization](ZH-TW-Theme-Localization) · [Localization](ZH-TW-Localization) · [Save & Lifecycle](ZH-TW-Save-Lifecycle) · [Save System](ZH-TW-Save-System) · [Publisher Trust & Security](ZH-TW-Trust-Security) · [Security Model](ZH-TW-Security-Model) · [Build & Troubleshooting](ZH-TW-Build-Troubleshooting) · [Testing & QA](ZH-TW-Testing-QA) · [Licensing & Publishing](ZH-TW-Licensing-Publishing) · [FAQ](ZH-TW-FAQ) · [Version 0.7.0](ZH-TW-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-FAQ) · [🌐](Languages)
