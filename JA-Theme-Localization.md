# テーマとローカライズ — LeoMiniGames v0.7.0

> **日本語 · v0.7.0 core documentation**

Host は一つの active theme と一つの localization flow を管理します。Modern content は semantic alias と GameI18n を使い、runtime での言語・テーマ変更を安全に処理します。

## v0.7.0 契約アンカー

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## 正規の技術リファレンス

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## 関連コアページ

- [開発者ガイド](JA-Developer-Guide)
- [ユーザーガイド](JA-User-Guide)
- [セーブとライフサイクル](JA-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
