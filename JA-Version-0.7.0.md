# v0.7.0 — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

このページでは LeoMiniGames v0.7.0 の Version 0.7.0 を詳しく説明します。ユーザー、開発者、パブリッシャー、メンテナー向けの実践手順と、正確なランタイム／パッケージ規則をまとめています。

**この言語は v0.7.0 アプリケーションでサポートされています。**

v0.7.0 の基本方針は、サポート対象の legacy コンテンツを壊さず、新しいコンテンツでは scoped host services、capability negotiation、明示的な検証を利用することです。

変更を完了と判断する前に、runtime 動作、resources、localization、persistence、lifecycle、input、audio、対象 desktop/mobile packaging を検証してください。

## 範囲と目的

> **日本語 · v0.7.0 core documentation**

v0.7.0 は互換性を優先した security/SDK release です。対応する v0.5/v0.6 RCC を維持しつつ、scoped services、より強い trust boundary、堅牢な persistence、modern package negotiation を導入します。

## v0.7.0 契約アンカー

- **Release focus:** compatibility-first security and SDK upgrade
- **Legacy packages:** preserved through scoped adapters and contained legacy mount support
- **Modern packages:** explicit API/capability negotiation
- **Persistence:** forced lifecycle saves + atomic checked save format
- **Security:** scoped external QML services + authoritative publisher trust
- **Developer tooling:** Developer Lab + diagnostics + session RCC validation

## 正規の技術リファレンス

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)

## 関連コアページ

- [アーキテクチャ](JA-Architecture)
- [信頼とセキュリティ](JA-Trust-Security)
- [ビルドとトラブルシューティング](JA-Build-Troubleshooting)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## ローカライズ済み契約概要

v0.7.0 では、対応済みの v0.5/v0.6 RCC パッケージは `api_version` が無くても有効です。modern package は `api_version` と `required_capabilities` を negotiation します。新しい RCC は内部 prefix `/` を使い、host により `qrc:/mods/<id>/` へ mount されます。従来の `/mods/<id>` layout は namespace がパッケージ内に完全に閉じている場合だけ互換経路として受け入れられます。外部 QML は別の `QQmlEngine` と game-scoped facade で動作し、権限を減らしますが process sandbox ではありません。永続 game state は `GameSave`、preferences は `GameSettings` を使います。Official/Verified/Native-L3 trust は `manifest.json` では作れず、authoritative な YoungLion metadata が必要です。Audio/haptics は optional capability で、安全に失敗できなければなりません。

## リリースと QA の要件

公開前には QML parsing と resources、`save → disk → reload → restore`、background/foreground と重要操作直後の終了、runtime の言語/テーマ変更、placeholder parity、desktop の mouse/keyboard と mobile の touch/safe-area、audio/haptics fallback、RCC namespace、trust metadata を確認します。CI、static validator、simulator、cross-build は証拠になりますが、実機 QA の代替ではありません。

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## 実践ワークフロー

1. Check the application/package version first.
2. Use v0.7.0 behavior when diagnosing v0.7.0 installs.
3. Document later behavior under a new version section/page.
4. Use migration notes when a later release changes an existing contract.

## 正確な v0.7.0 契約

Version-specific compatibility, security, SDK, build and documentation scope for LeoMiniGames v0.7.0.

- v0.7.0 is a compatibility-first security and SDK upgrade.
- Supported v0.5/v0.6 RCC packages remain valid through negotiation/adapters.
- New packages use explicit API/capability metadata and canonical RCC prefix /.
- Publisher trust is authoritative only from trusted YoungLion boundaries.
- Lifecycle force-save, scoped services, input portability and capability-aware audio are part of the v0.7.0 hardening work.
- Documentation statements on this page must not be silently changed to describe a future incompatible release.


### Runtime invariants

| Area | v0.7.0 invariant |
| --- | --- |
| Package compatibility | Supported v0.5/v0.6 RCC packages are not rejected merely for missing v0.7 metadata. |
| Modern package API | `api_version` / `required_capabilities` participate in negotiation; unknown hard requirements produce a readable incompatibility result. |
| RCC mount | Canonical internal prefix `/` is mounted below `qrc:/mods/<id>/`; legacy `/mods/<id>` is compatibility-only and namespace-contained. |
| External QML | Runs in a separate `QQmlEngine` with game-scoped service facades. This is privilege reduction, not a process sandbox. |
| Persistence | `GameSave` handles game state; `GameSettings` handles preferences; lifecycle background/close paths are durability boundaries. |
| Theme / i18n | Games should consume host theme/i18n services. Missing translations use deterministic fallback; theme changes should propagate through bindings. |
| Trust | `official`, `verified`, `native` or `plugin_level` values inside `manifest.json` cannot create authoritative trust. |
| Native/L3 | Separate reviewed path; not automatically allowed by license, manifest or source availability. |
| Optional hardware/backend | Audio/haptics capability failure must be non-fatal. |
| QA | Static validation and CI build success do not equal real-device verification. |




## 互換性と失敗ケース

- Do not backport future guarantees into the v0.7.0 historical contract.
- Do not remove compatibility notes merely because new packages no longer need them.
- Do not call configured CI lanes physically verified without device evidence.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## リリースチェックリスト

- [ ] v0.7.0 version scope is stated.
- [ ] Package/runtime identity and entry point are valid.
- [ ] QRC/RCC resources exist at the paths referenced by QML/manifest.
- [ ] User-visible strings use the localization system and placeholders are preserved.
- [ ] Persistent fields have both write and restore paths.
- [ ] Lifecycle/background/close persistence was exercised.
- [ ] Theme aliases and runtime theme switching were checked.
- [ ] Audio/haptics capability failure is safe.
- [ ] Mouse/keyboard and touch/mobile controls were reviewed where applicable.
- [ ] Publisher/trust claims come from authoritative metadata, not local manifest text.
- [ ] Static validator results are not presented as physical-device verification.

## Canonical repository references

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> API 名、manifest key、file format、trust semantics の正規定義は repository source です。翻訳と source が矛盾する場合は source contract が優先されます。

## 関連ページ

[Home](JA-Home) · [Getting Started](JA-Getting-Started) · [User Guide](JA-User-Guide) · [Architecture](JA-Architecture) · [Content System](JA-Content-System) · [Developer Guide](JA-Developer-Guide) · [Package & SDK](JA-Package-SDK) · [Host Services](JA-Host-Services) · [Plugin Levels](JA-Plugin-Levels) · [Theme & Localization](JA-Theme-Localization) · [Localization](JA-Localization) · [Save & Lifecycle](JA-Save-Lifecycle) · [Save System](JA-Save-System) · [Publisher Trust & Security](JA-Trust-Security) · [Security Model](JA-Security-Model) · [Build & Troubleshooting](JA-Build-Troubleshooting) · [Testing & QA](JA-Testing-QA) · [Licensing & Publishing](JA-Licensing-Publishing) · [FAQ](JA-FAQ) · [Version 0.7.0](JA-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Version-0.7.0) · [🌐](Languages)
