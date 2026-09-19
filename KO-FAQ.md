# FAQ — LeoMiniGames v0.7.0

> **한국어 · v0.7.0 core documentation**

이 FAQ는 v0.7.0의 compatibility, save, theme, trust, audio, package, validation 관련 자주 발생하는 질문을 다룹니다.

## v0.7.0 계약 기준

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## 정식 기술 레퍼런스

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## 관련 핵심 페이지

- [사용자 가이드](KO-User-Guide)
- [개발자 가이드](KO-Developer-Guide)
- [빌드 및 문제 해결](KO-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
