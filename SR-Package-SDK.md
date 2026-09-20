# Package & SDK — Српски — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Ова страница детаљно документује Package & SDK за LeoMiniGames v0.7.0 и спаја практичне кораке са тачним runtime и package правилима.

**Документација је потпуна на овом језику, али је језичка подршка апликације планирана и не тврди се за v0.7.0.**

Главни принцип је очување подржаног legacy садржаја и употреба scoped host services, capability negotiation и јасне validation за нови садржај.

Пре него што се промена сматра завршеном, проверите runtime понашање, ресурсе, localization, persistence, lifecycle, input, audio и одговарајући desktop/mobile packaging.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Локализовани сажетак уговора

У v0.7.0 подржани v0.5/v0.6 RCC пакети остају важећи и без `api_version`; модерни пакети преговарају `api_version` и `required_capabilities`. Нови RCC користи интерни prefix `/` и host га mount-ује под `qrc:/mods/<id>/`; историјски layout `/mods/<id>` прихвата се само када је namespace потпуно ограничен на пакет. Спољни QML ради у засебном `QQmlEngine` са game-scoped facade-ама; то смањује привилегије, али није process sandbox. Трајно стање игре припада `GameSave`, подешавања `GameSettings`, а Official/Verified/Native-L3 trust долази из ауторитативног YoungLion metadata, не из `manifest.json`. Audio и haptics су optional capabilities и морају безбедно да откажу.

## Захтеви за release и QA

Пре објављивања проверите QML/resources, `save → disk → reload → restore`, background/foreground и тренутно затварање после важне радње, runtime промену језика/теме, placeholder parity, desktop mouse/keyboard и mobile touch/safe-area, audio/haptics fallback, RCC namespace и trust metadata. CI, static validators, simulator и cross-build су докази, али не замењују QA на стварном уређају.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Практичан радни ток

1. Create Main.qml, manifest.json, assets and optional i18n/sfx files.
2. Use safe relative entry paths.
3. Compile with rcc -binary.
4. Inspect the package namespace and manifest before installation.
5. Test a clean install, update, rollback and removal path.

## Тачан v0.7.0 уговор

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


## Компатибилност и грешке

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

## Контролна листа издања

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

> API имена, manifest keys, file formats и trust semantics канонски су дефинисани у repository source. У случају сукоба важи source contract.

## Повезане странице

[Home](SR-Home) · [Getting Started](SR-Getting-Started) · [User Guide](SR-User-Guide) · [Architecture](SR-Architecture) · [Content System](SR-Content-System) · [Developer Guide](SR-Developer-Guide) · [Package & SDK](SR-Package-SDK) · [Host Services](SR-Host-Services) · [Plugin Levels](SR-Plugin-Levels) · [Theme & Localization](SR-Theme-Localization) · [Localization](SR-Localization) · [Save & Lifecycle](SR-Save-Lifecycle) · [Save System](SR-Save-System) · [Publisher Trust & Security](SR-Trust-Security) · [Security Model](SR-Security-Model) · [Build & Troubleshooting](SR-Build-Troubleshooting) · [Testing & QA](SR-Testing-QA) · [Licensing & Publishing](SR-Licensing-Publishing) · [FAQ](SR-FAQ) · [Version 0.7.0](SR-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Package-SDK) · [🌐](Languages)
