# Testing & QA — Türkçe — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Bu sayfa LeoMiniGames v0.7.0 için Testing & QA konusunu ayrıntılı biçimde açıklar. Kullanıcı, geliştirici, yayıncı ve bakım yapan kişiler için pratik adımlar ile kesin çalışma zamanı/paket kurallarını birlikte verir.

**Bu dil v0.7.0 uygulama çalışma zamanında desteklenmektedir.**

v0.7.0’daki temel kural, desteklenen eski içeriği kırmadan yeni içeriği scoped host servislerine, capability negotiation modeline ve açık doğrulama kurallarına taşımaktır.

Bir değişiklik tamamlanmış sayılmadan önce runtime davranışı, kaynaklar, yerelleştirme, kalıcılık, lifecycle, input, audio ve ilgili masaüstü/mobil paketleme yolu doğrulanmalıdır.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Yerelleştirilmiş sözleşme özeti

v0.7.0’da desteklenen v0.5/v0.6 RCC paketleri `api_version` içermediği için reddedilmez; modern paketler `api_version` ve `required_capabilities` üzerinden negotiation yapar. Yeni RCC paketlerinde dahili prefix `/` kullanılır ve host bunları `qrc:/mods/<id>/` altına mount eder; tarihsel `/mods/<id>` düzeni yalnız namespace tamamen paket içinde kaldığında kabul edilir. Harici QML ayrı bir `QQmlEngine` içinde oyun-kapsamlı facade’larla çalışır; bu privilege reduction sağlar fakat process sandbox değildir. Kalıcı oyun durumu `GameSave`, tercihler `GameSettings` içindir. Official/Verified/Native-L3 güveni `manifest.json` içinden üretilemez; authoritative YoungLion trust metadata gerekir. Audio ve haptics opsiyonel capability’dir ve hata durumunda güvenli biçimde devre dışı kalmalıdır.

## Yayın ve QA beklentileri

Yayınlamadan önce QML parse/resource yollarını, `save → disk → reload → restore` zincirini, background/foreground ve işlemden hemen sonra kapanma durumlarını, runtime dil/tema değişimini, placeholder parity’yi, desktop mouse/keyboard ile mobil touch/safe-area yollarını, audio/haptics fallback’ini, RCC namespace’ini ve trust metadata’yı test et. CI, statik validator, simulator ve cross-build sonuçları kanıttır; gerçek cihaz QA’sının yerine geçmez.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Pratik çalışma akışı

1. Run validators and unit/CTest coverage.
2. Exercise clean install/update/uninstall and legacy package fixtures.
3. Test save → disk → reload → restore equality.
4. Switch theme/language at runtime.
5. Test mouse/keyboard and touch/swipe/drag.
6. Background/foreground and close immediately after important actions.
7. Record what was physically tested versus only statically reviewed.

## Kesin v0.7.0 sözleşmesi

Developer, adversarial Bug Hunter and multi-platform Gamer/QA verification across static checks, runtime, persistence, packaging and player experience.

- Developer fixes implementation and integration issues.
- Bug Hunter tries to break QML/runtime, resources, save, i18n, audio, lifecycle, packaging and compatibility.
- Gamer/QA evaluates controls, responsiveness, onboarding, progression, feedback and performance on target platforms.
- Validator PASS is evidence, not proof of physical-device behavior.
- Regression audit follows fixes before completion.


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
Developer -> Analyst/Bug Hunter -> Fix -> Gamer/QA
          -> Improvement -> Regression Audit -> Re-test
```


## Uyumluluk ve hata durumları

- Do not mark a platform verified merely because a cross-build passed.
- Do not stop after the first fixed bug; rerun regression tests.
- Do not treat “works” as sufficient if controls or feedback are poor.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Yayın kontrol listesi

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

- [`BUG_HUNTER_AUDIT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUG_HUNTER_AUDIT.md)
- [`GAMER_AUDIT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/GAMER_AUDIT.md)
- [`BUILD_MATRIX.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/BUILD_MATRIX.md)

> API adları, manifest anahtarları, dosya biçimleri ve güven semantiği için kaynak kod kanoniktir. Çeviri ile kaynak arasında uyuşmazlık varsa kaynak sözleşmesi geçerlidir.

## İlgili sayfalar

[Home](TR-Home) · [Getting Started](TR-Getting-Started) · [User Guide](TR-User-Guide) · [Architecture](TR-Architecture) · [Content System](TR-Content-System) · [Developer Guide](TR-Developer-Guide) · [Package & SDK](TR-Package-SDK) · [Host Services](TR-Host-Services) · [Plugin Levels](TR-Plugin-Levels) · [Theme & Localization](TR-Theme-Localization) · [Localization](TR-Localization) · [Save & Lifecycle](TR-Save-Lifecycle) · [Save System](TR-Save-System) · [Publisher Trust & Security](TR-Trust-Security) · [Security Model](TR-Security-Model) · [Build & Troubleshooting](TR-Build-Troubleshooting) · [Testing & QA](TR-Testing-QA) · [Licensing & Publishing](TR-Licensing-Publishing) · [FAQ](TR-FAQ) · [Version 0.7.0](TR-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Testing-QA) · [🌐](Languages)
