# 개발자 가이드 — LeoMiniGames v0.7.0

> **한국어 · v0.7.0 core documentation**

게임/mod 개발자는 별도의 save, theme, i18n, audio, lifecycle 시스템을 만들기보다 host service를 사용해야 합니다. Legacy package는 유지되며 modern package는 API/capability 요구사항을 선언할 수 있습니다.

## v0.7.0 계약 기준

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## 정식 기술 레퍼런스

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## 관련 핵심 페이지

- [패키지 및 SDK](KO-Package-SDK)
- [테마 및 현지화](KO-Theme-Localization)
- [저장 및 라이프사이클](KO-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
