# Save System — Oʻzbekcha — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Bu sahifa LeoMiniGames v0.7.0 uchun Save System mavzusini batafsil hujjatlashtiradi va amaliy qadamlarni aniq runtime hamda package qoidalari bilan birlashtiradi.

**Hujjatlar bu tilda toʻliq, ammo ilovaning til qoʻllab-quvvatlashi rejalashtirilgan va v0.7.0 uchun mavjud deb daʼvo qilinmaydi.**

Asosiy tamoyil qoʻllab-quvvatlanadigan legacy kontentni saqlash va yangi kontentda scoped host services, capability negotiation hamda aniq validation ishlatishdir.

Oʻzgarish tugallangan deb hisoblanishidan oldin runtime xatti-harakati, resources, localization, persistence, lifecycle, input, audio va tegishli desktop/mobile packaging yoʻlini tekshiring.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Mahalliylashtirilgan shartnoma xulosasi

v0.7.0 da qo‘llab-quvvatlanadigan v0.5/v0.6 RCC paketlari `api_version` bo‘lmasa ham haqiqiy qoladi; zamonaviy paketlar `api_version` va `required_capabilities` orqali kelishadi. Yangi RCC ichki `/` prefiksidan foydalanadi va host ularni `qrc:/mods/<id>/` ostiga mount qiladi; tarixiy `/mods/<id>` layout faqat namespace to‘liq paket ichida cheklanganda qabul qilinadi. Tashqi QML alohida `QQmlEngine` ichida game-scoped facade bilan ishlaydi; bu imtiyozlarni kamaytiradi, ammo process sandbox emas. Doimiy game state `GameSave`, preferences `GameSettings` orqali boshqariladi, Official/Verified/Native-L3 trust esa `manifest.json`dan emas, vakolatli YoungLion metadata’dan keladi. Audio va haptics optional capability bo‘lib, xatoda xavfsiz o‘chishi kerak.

## Release va QA talablari

Nashrdan oldin QML/resources, `save → disk → reload → restore`, background/foreground va muhim amaldan keyingi darhol yopilish, runtime til/tema almashinuvi, placeholder parity, desktop mouse/keyboard va mobile touch/safe-area, audio/haptics fallback, RCC namespace va trust metadata tekshirilishi kerak. CI, static validator, simulator va cross-build dalil beradi, ammo real qurilma QA o‘rnini bosmaydi.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Amaliy ish jarayoni

1. Set game state in the GameSave working map.
2. Call save(slot) or autosave at appropriate boundaries.
3. On load, validate magic/namespace/header/hash before exposing state.
4. Run ordered migrations when save schema is older.
5. After restore/migration, compare restored gameplay state with the original expected state.

## Aniq v0.7.0 shartnomasi

The .lmgsave binary contract, CBOR payload, SHA-256 integrity, QSaveFile atomic commit, backup behavior and schema migration chain.

- Each game is sandboxed under saves/<gameId>/.
- Slot names are restricted tokens.
- .lmgsave contains magic, CBOR-header length, metadata header and a CBOR map payload.
- The header records format version, game ID/version, save schema, UTC timestamp and SHA-256.
- Before replacing a valid primary file, a backup is written; restoreBackup validates before copying.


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
.lmgsave
1. 8-byte LMGSAVE\0 magic
2. 32-bit big-endian CBOR-header length
3. CBOR header: format version, game ID/version, save schema, UTC timestamp, SHA-256
4. CBOR map payload
```


## Moslik va xato holatlari

- Do not assume a successful set() call means data reached disk.
- Do not bypass the game namespace.
- Do not rewrite backup schema metadata during a raw restore.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Reliz tekshiruv roʻyxati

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

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)

> API nomlari, manifest keys, file formats va trust semantics repository source ichida kanonikdir. Ziddiyat bo‘lsa source contract ustun.

## Bogʻliq sahifalar

[Home](UZ-Home) · [Getting Started](UZ-Getting-Started) · [User Guide](UZ-User-Guide) · [Architecture](UZ-Architecture) · [Content System](UZ-Content-System) · [Developer Guide](UZ-Developer-Guide) · [Package & SDK](UZ-Package-SDK) · [Host Services](UZ-Host-Services) · [Plugin Levels](UZ-Plugin-Levels) · [Theme & Localization](UZ-Theme-Localization) · [Localization](UZ-Localization) · [Save & Lifecycle](UZ-Save-Lifecycle) · [Save System](UZ-Save-System) · [Publisher Trust & Security](UZ-Trust-Security) · [Security Model](UZ-Security-Model) · [Build & Troubleshooting](UZ-Build-Troubleshooting) · [Testing & QA](UZ-Testing-QA) · [Licensing & Publishing](UZ-Licensing-Publishing) · [FAQ](UZ-FAQ) · [Version 0.7.0](UZ-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Save-System) · [🌐](Languages)
