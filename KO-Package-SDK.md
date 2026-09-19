# 패키지 및 SDK — LeoMiniGames v0.7.0

> **한국어 · v0.7.0 core documentation**

일반 다운로드 게임/mod는 rcc-v1 형식을 유지합니다. Modern package는 표준 resource prefix와 선택적 v0.7 metadata를 사용하며 manifest가 스스로 Verified, Official, Native/L3 권한을 부여할 수 없습니다.

## v0.7.0 계약 기준

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## 정식 기술 레퍼런스

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## 관련 핵심 페이지

- [개발자 가이드](KO-Developer-Guide)
- [아키텍처](KO-Architecture)
- [신뢰 및 보안](KO-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
