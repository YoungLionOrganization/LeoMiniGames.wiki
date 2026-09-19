# Publisher Trust & Security — Bahasa Melayu — LeoMiniGames v0.7.0

> **Bahasa Melayu · LeoMiniGames v0.7.0 · documentation complete / app language planned**

Halaman ini mendokumenkan Publisher Trust & Security untuk LeoMiniGames v0.7.0 secara terperinci serta menggabungkan langkah praktikal dengan peraturan runtime dan pakej yang tepat.

**Dokumentasi lengkap dalam bahasa ini, tetapi sokongan bahasa aplikasi masih dirancang dan tidak dinyatakan sebagai disokong dalam v0.7.0.**

Prinsip utama ialah mengekalkan kandungan legacy yang disokong sambil menggunakan scoped host services, capability negotiation dan validasi jelas untuk kandungan baharu.

Sebelum perubahan dianggap selesai, semak tingkah laku runtime, resources, localization, persistence, lifecycle, input, audio dan laluan packaging desktop/mobile berkaitan.

## Skop dan tujuan

Publisher badges, catalog authority, external-content trust, Developer Mode restrictions and Native/L3 authorization boundaries.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Aliran kerja praktikal

1. Validate package structure and SHA-256.
2. Resolve publisher trust only from the canonical trusted boundary.
3. Create scoped services and external engine.
4. Deny undeclared modern network access.
5. Record diagnostics without leaking tokens or private save data.

## Kontrak v0.7.0 tepat

Publisher badges, catalog authority, external-content trust, Developer Mode restrictions and Native/L3 authorization boundaries.

- External RCC QML/JS is treated as untrusted application content.
- Official/Verified/Native trust comes only from authoritative YoungLion trust metadata, not manifest claims.
- Custom catalogs cannot mint YoungLion Official/Verified/Native-L3 badges.
- Developer-local RCCs are session-only and cannot escalate to Native/L3.
- Native loading is separately reviewed/hash-gated and disabled dynamically on Android/iOS.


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




## Keserasian dan keadaan gagal

- A green/gold badge is a trust property, not a package preference.
- Separate QQmlEngine is not full hostile-code containment.
- Never persist raw developer credentials merely for convenience.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Senarai semak keluaran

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

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

> Nama API, manifest keys, file formats dan trust semantics adalah kanonik dalam repository source. Jika berlaku konflik, source contract diutamakan.

## Halaman berkaitan

[Home](MS-Home) · [Getting Started](MS-Getting-Started) · [User Guide](MS-User-Guide) · [Architecture](MS-Architecture) · [Content System](MS-Content-System) · [Developer Guide](MS-Developer-Guide) · [Package & SDK](MS-Package-SDK) · [Host Services](MS-Host-Services) · [Plugin Levels](MS-Plugin-Levels) · [Theme & Localization](MS-Theme-Localization) · [Localization](MS-Localization) · [Save & Lifecycle](MS-Save-Lifecycle) · [Save System](MS-Save-System) · [Publisher Trust & Security](MS-Trust-Security) · [Security Model](MS-Security-Model) · [Build & Troubleshooting](MS-Build-Troubleshooting) · [Testing & QA](MS-Testing-QA) · [Licensing & Publishing](MS-Licensing-Publishing) · [FAQ](MS-FAQ) · [Version 0.7.0](MS-Version-0.7.0)
