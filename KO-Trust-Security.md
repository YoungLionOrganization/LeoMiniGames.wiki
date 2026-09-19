# 신뢰 및 보안 — LeoMiniGames v0.7.0

> **한국어 · v0.7.0 core documentation**

외부 RCC content는 검증 전까지 신뢰하지 않습니다. Host는 namespace, capabilities, publisher trust를 검증하고 Native/L3는 별도의 고신뢰 경로로 유지합니다.

## v0.7.0 계약 기준

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## 정식 기술 레퍼런스

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## 관련 핵심 페이지

- [아키텍처](KO-Architecture)
- [패키지 및 SDK](KO-Package-SDK)
- [빌드 및 문제 해결](KO-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
