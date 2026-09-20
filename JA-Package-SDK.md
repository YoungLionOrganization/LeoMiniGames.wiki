# パッケージとSDK — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

このページでは LeoMiniGames v0.7.0 の Package & SDK を詳しく説明します。ユーザー、開発者、パブリッシャー、メンテナー向けの実践手順と、正確なランタイム／パッケージ規則をまとめています。

**この言語は v0.7.0 アプリケーションでサポートされています。**

v0.7.0 の基本方針は、サポート対象の legacy コンテンツを壊さず、新しいコンテンツでは scoped host services、capability negotiation、明示的な検証を利用することです。

変更を完了と判断する前に、runtime 動作、resources、localization、persistence、lifecycle、input、audio、対象 desktop/mobile packaging を検証してください。

## 範囲と目的

> **日本語 · v0.7.0 core documentation**

通常の配布ゲーム/mod は rcc-v1 を維持します。Modern package は標準 resource prefix と任意の v0.7 metadata を使用し、manifest 自身が Verified、Official、Native/L3 権限を付与することはできません。

## v0.7.0 契約アンカー

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## 正規の技術リファレンス

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## 関連コアページ

- [開発者ガイド](JA-Developer-Guide)
- [アーキテクチャ](JA-Architecture)
- [信頼とセキュリティ](JA-Trust-Security)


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

1. Create Main.qml, manifest.json, assets and optional i18n/sfx files.
2. Use safe relative entry paths.
3. Compile with rcc -binary.
4. Inspect the package namespace and manifest before installation.
5. Test a clean install, update, rollback and removal path.

## 正確な v0.7.0 契約

RCC v1 package layout, manifest metadata, optional modern fields, resource namespace and SDK-facing authoring rules.

- The package format remains rcc-v1 for compatibility.
- Canonical internal RCC prefix is /; host mount becomes /mods/<id>.
- Legacy /mods/<id> prefixes are accepted only when fully namespace-contained.
- Modern fields include api_version, required_capabilities and optional save/settings/i18n metadata.
- schemas/plugin-manifest.schema.json is the machine-readable manifest schema.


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


```text
RCC internal prefix: /
manifest.json
Main.qml
assets/
i18n/
sfx/

Runtime mount:
qrc:/mods/<id>/manifest.json
qrc:/mods/<id>/Main.qml
```

```bash
rcc -binary mod.qrc -o <id>-<version>.rcc
```


## 互換性と失敗ケース

- Never bake unrelated host namespaces such as /themes into a game RCC.
- Do not reinterpret legacy generic capabilities as hard v0.7 requirements.
- Do not treat plugin_level in the manifest as trust evidence.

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

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)
- [`mod-sdk/README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/mod-sdk/README.md)

> API 名、manifest key、file format、trust semantics の正規定義は repository source です。翻訳と source が矛盾する場合は source contract が優先されます。

## 関連ページ

[Home](JA-Home) · [Getting Started](JA-Getting-Started) · [User Guide](JA-User-Guide) · [Architecture](JA-Architecture) · [Content System](JA-Content-System) · [Developer Guide](JA-Developer-Guide) · [Package & SDK](JA-Package-SDK) · [Host Services](JA-Host-Services) · [Plugin Levels](JA-Plugin-Levels) · [Theme & Localization](JA-Theme-Localization) · [Localization](JA-Localization) · [Save & Lifecycle](JA-Save-Lifecycle) · [Save System](JA-Save-System) · [Publisher Trust & Security](JA-Trust-Security) · [Security Model](JA-Security-Model) · [Build & Troubleshooting](JA-Build-Troubleshooting) · [Testing & QA](JA-Testing-QA) · [Licensing & Publishing](JA-Licensing-Publishing) · [FAQ](JA-FAQ) · [Version 0.7.0](JA-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Package-SDK) · [🌐](Languages)
