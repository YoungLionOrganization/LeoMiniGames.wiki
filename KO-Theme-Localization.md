# 테마 및 현지화 — LeoMiniGames v0.7.0

> **한국어 · v0.7.0 core documentation**

Host는 하나의 active theme과 하나의 localization flow를 관리합니다. Modern content는 semantic alias와 GameI18n을 사용해 runtime 언어/테마 변경을 안전하게 처리합니다.

## v0.7.0 계약 기준

- **Theme service:** GameTheme / ThemeRuntime
- **Theme rule:** semantic aliases over hard-coded presentation values
- **Theme package:** data-only RCC
- **Translation service:** `GameI18n`
- **Fallback:** requested locale → base language → package default → English → fallback/key
- **Runtime changes:** language/theme changes should propagate without restart when APIs are used correctly

## 정식 기술 레퍼런스

- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)
- [`docs/UI_COMPONENTS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/UI_COMPONENTS.md)

## 관련 핵심 페이지

- [개발자 가이드](KO-Developer-Guide)
- [사용자 가이드](KO-User-Guide)
- [저장 및 라이프사이클](KO-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
