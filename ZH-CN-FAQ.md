# 常见问题 — LeoMiniGames v0.7.0

> **简体中文 · v0.7.0 core documentation**

本 FAQ 汇总 v0.7.0 中常见的 compatibility、save、theme、trust、audio、package 和 validation 问题。

## v0.7.0 合约锚点

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## 权威技术参考

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## 相关核心页面

- [用户指南](ZH-CN-User-Guide)
- [开发者指南](ZH-CN-Developer-Guide)
- [构建与故障排查](ZH-CN-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
