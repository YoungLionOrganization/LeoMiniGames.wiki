# 常見問題 — LeoMiniGames v0.7.0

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

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
