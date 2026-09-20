# Paket və SDK — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Bu səhifə LeoMiniGames v0.7.0 üçün Package & SDK mövzusunu ətraflı izah edir. İstifadəçi, tərtibatçı, publisher və maintainer üçün praktik addımları dəqiq runtime və paket qaydaları ilə birləşdirir.

**Bu dil v0.7.0 tətbiq runtime-da dəstəklənir.**

v0.7.0-da əsas prinsip dəstəklənən köhnə məzmunu sındırmadan yeni məzmunu scoped host servislərinə, capability negotiation modelinə və açıq validasiyaya keçirməkdir.

Dəyişiklik tamamlanmış sayılmadan əvvəl runtime davranışı, resurslar, lokalizasiya, yaddaş, lifecycle, input, audio və uyğun desktop/mobile paketləmə yolu yoxlanmalıdır.

## Əhatə dairəsi və məqsəd

> **Azərbaycanca · v0.7.0 core documentation**

Adi yüklənən oyun/mod paketləri rcc-v1 formatını saxlayır. Modern paketlər kanonik resource prefix və v0.7 metadata-dan istifadə edir; Verified, Official və Native/L3 səlahiyyəti manifest daxilindən öz-özünə verilə bilməz.

## v0.7.0 müqavilə dayaqları

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Kanonik texniki istinadlar

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Əlaqəli əsas səhifələr

- [Tərtibatçı bələdçisi](AZ-Developer-Guide)
- [Arxitektura](AZ-Architecture)
- [Etibar və təhlükəsizlik](AZ-Trust-Security)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Lokallaşdırılmış müqavilə xülasəsi

v0.7.0-da dəstəklənən v0.5/v0.6 RCC paketləri `api_version` olmadığına görə rədd edilmir; müasir paketlər `api_version` və `required_capabilities` vasitəsilə razılaşdırılır. Yeni RCC paketləri daxili `/` prefiksindən istifadə edir və host onları `qrc:/mods/<id>/` altında mount edir; tarixi `/mods/<id>` quruluşu yalnız namespace tam paket daxilində qaldıqda qəbul olunur. Xarici QML ayrıca `QQmlEngine` daxilində oyun-səviyyəli facade-larla işləyir; bu səlahiyyəti azaldır, amma process sandbox deyil. Davamlı oyun vəziyyəti `GameSave`, seçimlər `GameSettings` üçündür. Official/Verified/Native-L3 etibarı `manifest.json` ilə yaradıla bilməz; authoritative YoungLion trust metadata tələb olunur. Audio və haptics opsional capability-dir və uğursuzluq zamanı təhlükəsiz şəkildə susmalıdır.

## Yayım və QA gözləntiləri

Yayımdan əvvəl QML parse və resource yollarını, `save → disk → reload → restore` zəncirini, background/foreground və vacib əməliyyatdan dərhal sonrakı bağlanmanı, runtime dil/tema dəyişməsini, placeholder parity-ni, desktop mouse/keyboard və mobil touch/safe-area yollarını, audio/haptics fallback-ni, RCC namespace-i və trust metadata-nı yoxla. CI, statik validator, simulator və cross-build nəticələri sübutdur, lakin real cihaz QA-sını əvəz etmir.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktik iş axını

1. Create Main.qml, manifest.json, assets and optional i18n/sfx files.
2. Use safe relative entry paths.
3. Compile with rcc -binary.
4. Inspect the package namespace and manifest before installation.
5. Test a clean install, update, rollback and removal path.

## Dəqiq v0.7.0 müqaviləsi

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


## Uyğunluq və xəta halları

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

## Yayım yoxlama siyahısı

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

> API adları, manifest açarları, fayl formatları və trust semantikası üçün repository source kanonikdir. Tərcümə ilə source ziddiyyət təşkil edərsə source müqaviləsi əsasdır.

## Əlaqəli səhifələr

[Home](AZ-Home) · [Getting Started](AZ-Getting-Started) · [User Guide](AZ-User-Guide) · [Architecture](AZ-Architecture) · [Content System](AZ-Content-System) · [Developer Guide](AZ-Developer-Guide) · [Package & SDK](AZ-Package-SDK) · [Host Services](AZ-Host-Services) · [Plugin Levels](AZ-Plugin-Levels) · [Theme & Localization](AZ-Theme-Localization) · [Localization](AZ-Localization) · [Save & Lifecycle](AZ-Save-Lifecycle) · [Save System](AZ-Save-System) · [Publisher Trust & Security](AZ-Trust-Security) · [Security Model](AZ-Security-Model) · [Build & Troubleshooting](AZ-Build-Troubleshooting) · [Testing & QA](AZ-Testing-QA) · [Licensing & Publishing](AZ-Licensing-Publishing) · [FAQ](AZ-FAQ) · [Version 0.7.0](AZ-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Package-SDK) · [🌐](Languages)
