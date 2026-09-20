# Tərtibatçı bələdçisi — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Bu səhifə LeoMiniGames v0.7.0 üçün Developer Guide mövzusunu ətraflı izah edir. İstifadəçi, tərtibatçı, publisher və maintainer üçün praktik addımları dəqiq runtime və paket qaydaları ilə birləşdirir.

**Bu dil v0.7.0 tətbiq runtime-da dəstəklənir.**

v0.7.0-da əsas prinsip dəstəklənən köhnə məzmunu sındırmadan yeni məzmunu scoped host servislərinə, capability negotiation modelinə və açıq validasiyaya keçirməkdir.

Dəyişiklik tamamlanmış sayılmadan əvvəl runtime davranışı, resurslar, lokalizasiya, yaddaş, lifecycle, input, audio və uyğun desktop/mobile paketləmə yolu yoxlanmalıdır.

## Əhatə dairəsi və məqsəd

> **Azərbaycanca · v0.7.0 core documentation**

Oyun/mod müəllifləri ayrıca save, theme, i18n, audio və lifecycle sistemi yaratmaq əvəzinə host servislərindən istifadə etməlidir. Legacy paketlər qalır, modern paketlər API və capability tələblərini bildirə bilər.

## v0.7.0 müqavilə dayaqları

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Kanonik texniki istinadlar

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Əlaqəli əsas səhifələr

- [Paket və SDK](AZ-Package-SDK)
- [Tema və lokallaşdırma](AZ-Theme-Localization)
- [Saxlama və həyat dövrü](AZ-Save-Lifecycle)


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

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## Dəqiq v0.7.0 müqaviləsi

Authoring maintainable games/mods for v0.7.0 with Qt Quick, host services, compatibility discipline and cross-platform behavior.

- Use QtQuick/QtQuick.Controls; do not import the private LeoMiniGames QML module.
- Use GameSave for progress, GameSettings for preferences, GameStats/Achievements for counters and unlocks.
- Use Viewport and GameInput instead of assuming fixed geometry or keyboard layout.
- Use GameI18n and GameTheme rather than hardcoded user-visible strings and presentation values.
- Treat audio/haptics as capabilities that may be unavailable.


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


```qml
// Preferences only
GameSettings.setValue("difficulty", "hard")

// Gameplay state
GameSave.set("coins", coins)
GameSave.autosave()

// Localized text
text: GameI18n.text("shop.buy", "Buy")

// Semantic presentation
color: GameTheme.color("alias.text.primary")
```


## Uyğunluq və xəta halları

- Do not store coins/levels/inventory in QSettings.
- Do not assume Component.onCompleted has final viewport dimensions.
- Do not rely on arbitrary filesystem access from external QML.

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

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

> API adları, manifest açarları, fayl formatları və trust semantikası üçün repository source kanonikdir. Tərcümə ilə source ziddiyyət təşkil edərsə source müqaviləsi əsasdır.

## Əlaqəli səhifələr

[Home](AZ-Home) · [Getting Started](AZ-Getting-Started) · [User Guide](AZ-User-Guide) · [Architecture](AZ-Architecture) · [Content System](AZ-Content-System) · [Developer Guide](AZ-Developer-Guide) · [Package & SDK](AZ-Package-SDK) · [Host Services](AZ-Host-Services) · [Plugin Levels](AZ-Plugin-Levels) · [Theme & Localization](AZ-Theme-Localization) · [Localization](AZ-Localization) · [Save & Lifecycle](AZ-Save-Lifecycle) · [Save System](AZ-Save-System) · [Publisher Trust & Security](AZ-Trust-Security) · [Security Model](AZ-Security-Model) · [Build & Troubleshooting](AZ-Build-Troubleshooting) · [Testing & QA](AZ-Testing-QA) · [Licensing & Publishing](AZ-Licensing-Publishing) · [FAQ](AZ-FAQ) · [Version 0.7.0](AZ-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Developer-Guide) · [🌐](Languages)
