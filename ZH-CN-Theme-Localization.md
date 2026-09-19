# 主题与本地化 — LeoMiniGames v0.7.0

> **简体中文 · v0.7.0 core documentation**

Host 管理一个 active theme 和统一 localization flow。Modern content 使用 semantic alias 与 GameI18n，以安全处理运行时语言和主题切换。

## v0.7.0 合约锚点

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## 权威技术参考

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## 相关核心页面

- [开发者指南](ZH-CN-Developer-Guide)
- [用户指南](ZH-CN-User-Guide)
- [存档与生命周期](ZH-CN-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
