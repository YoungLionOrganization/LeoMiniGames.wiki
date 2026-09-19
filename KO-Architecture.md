# 아키텍처 — LeoMiniGames v0.7.0

> **한국어 · v0.7.0 core documentation**

v0.7.0 아키텍처는 shell, Game Host, 외부 QML runtime, 게임 범위 host service를 분리합니다. 하위 호환성은 무제한 host 접근을 복원하지 않고 adapter와 package negotiation으로 유지됩니다.

## v0.7.0 계약 기준

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## 정식 기술 레퍼런스

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## 관련 핵심 페이지

- [개발자 가이드](KO-Developer-Guide)
- [패키지 및 SDK](KO-Package-SDK)
- [신뢰 및 보안](KO-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
