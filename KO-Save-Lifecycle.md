# 저장 및 라이프사이클 — LeoMiniGames v0.7.0

> **한국어 · v0.7.0 core documentation**

게임 상태는 QSettings가 아니라 GameSave로 저장합니다. v0.7은 제한된 CBOR save, SHA-256, atomic write, backup, 순차 migration, lifecycle 경계의 forced save를 사용합니다.

## v0.7.0 계약 기준

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## 정식 기술 레퍼런스

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## 관련 핵심 페이지

- [개발자 가이드](KO-Developer-Guide)
- [신뢰 및 보안](KO-Trust-Security)
- [FAQ](KO-FAQ)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
