# اردو — LeoMiniGames Wiki

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

یہ صفحہ LeoMiniGames v0.7.0 کے لیے Home کو تفصیل سے دستاویزی شکل دیتا ہے اور عملی مراحل کو درست runtime اور package قواعد کے ساتھ جوڑتا ہے۔

**اس زبان میں دستاویزات مکمل ہیں، لیکن ایپ کی زبان کی معاونت منصوبہ بندی میں ہے اور v0.7.0 کے لیے معاون ہونے کا دعویٰ نہیں کیا جاتا۔**

بنیادی اصول یہ ہے کہ معاون legacy مواد کو برقرار رکھا جائے اور نئے مواد میں scoped host services، capability negotiation اور واضح validation استعمال کی جائے۔

تبدیلی کو مکمل سمجھنے سے پہلے runtime رویہ، resources، localization، persistence، lifecycle، input، audio اور متعلقہ desktop/mobile packaging راستے کی جانچ کریں۔

## دائرہ اور مقصد

> **Planned documentation locale · v0.7.0**

یہ زبان مستقبل میں دستاویزات کی توسیع کے لیے تیار کی گئی ہے۔ LeoMiniGames v0.7.0 ابھی اسے موجودہ app locale کے طور پر پیش نہیں کرتا۔

This page reserves a stable wiki namespace for future translation work. It does **not** claim v0.7.0 application/runtime support.

- [English documentation](EN-Home)
- [Languages and coverage](Languages)
- [Language expansion policy](Language-Expansion-Policy)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## مقامی معاہدے کا خلاصہ

v0.7.0 میں معاون v0.5/v0.6 RCC پیکیجز `api_version` نہ ہونے کے باوجود درست رہتے ہیں؛ جدید پیکیجز `api_version` اور `required_capabilities` پر negotiation کرتے ہیں۔ نئے RCC اندرونی prefix `/` استعمال کرتے ہیں اور host انہیں `qrc:/mods/<id>/` کے تحت mount کرتا ہے؛ تاریخی `/mods/<id>` layout صرف اسی وقت قبول ہوتا ہے جب namespace مکمل طور پر پیکیج کے اندر محدود ہو۔ External QML الگ `QQmlEngine` میں game-scoped facade کے ساتھ چلتا ہے؛ اس سے privileges کم ہوتے ہیں مگر یہ process sandbox نہیں ہے۔ مستقل game state `GameSave`، preferences `GameSettings` میں رہتے ہیں، جبکہ Official/Verified/Native-L3 trust `manifest.json` سے نہیں بلکہ authoritative YoungLion metadata سے آتا ہے۔ Audio اور haptics optional capabilities ہیں اور failure کی صورت میں محفوظ طریقے سے degrade ہونے چاہییں۔

## Release اور QA تقاضے

اشاعت سے پہلے QML/resources، `save → disk → reload → restore`، background/foreground اور اہم کارروائی کے فوراً بعد close، runtime زبان/theme تبدیلی، placeholder parity، desktop mouse/keyboard اور mobile touch/safe-area، audio/haptics fallback، RCC namespace اور trust metadata کی جانچ کریں۔ CI، static validators، simulators اور cross-build ثبوت ہیں مگر real-device QA کی جگہ نہیں لیتے۔

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## عملی ورک فلو

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## درست v0.7.0 معاہدہ

Navigation hub for the v0.7.0 documentation set, language status and the split between end-user, developer and canonical reference material.

- Use this language Home as the starting point for localized documentation.
- Runtime-supported and documentation-only languages are distinguished explicitly.
- The English canonical reference remains the source for exact API, ABI, manifest and trust semantics.
- The wiki targets v0.7.0; later behavior must be versioned rather than silently rewriting historical guarantees.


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




## مطابقت اور خرابی کی صورتیں

- Do not interpret documentation availability as proof of runtime language support.
- Do not copy old private host APIs into new packages.
- Do not treat a wiki translation as authority over repository source.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## ریلیز چیک لسٹ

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

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)

> API نام، manifest keys، file formats اور trust semantics کے لیے repository source canonical ہے۔ اختلاف کی صورت میں source contract معتبر ہوگا۔

## متعلقہ صفحات

[Home](UR-Home) · [Getting Started](UR-Getting-Started) · [User Guide](UR-User-Guide) · [Architecture](UR-Architecture) · [Content System](UR-Content-System) · [Developer Guide](UR-Developer-Guide) · [Package & SDK](UR-Package-SDK) · [Host Services](UR-Host-Services) · [Plugin Levels](UR-Plugin-Levels) · [Theme & Localization](UR-Theme-Localization) · [Localization](UR-Localization) · [Save & Lifecycle](UR-Save-Lifecycle) · [Save System](UR-Save-System) · [Publisher Trust & Security](UR-Trust-Security) · [Security Model](UR-Security-Model) · [Build & Troubleshooting](UR-Build-Troubleshooting) · [Testing & QA](UR-Testing-QA) · [Licensing & Publishing](UR-Licensing-Publishing) · [FAQ](UR-FAQ) · [Version 0.7.0](UR-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
