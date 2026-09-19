# 主題與在地化 — LeoMiniGames v0.7.0

> **繁體中文 · v0.7.0 core documentation**

Host 管理一個 active theme 與統一 localization flow。Modern content 使用 semantic alias 與 GameI18n，以安全處理 runtime 語言/主題切換。

## v0.7.0 契約錨點

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## 權威技術參考

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## 相關核心頁面

- [開發者指南](ZH-TW-Developer-Guide)
- [使用者指南](ZH-TW-User-Guide)
- [存檔與生命週期](ZH-TW-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
