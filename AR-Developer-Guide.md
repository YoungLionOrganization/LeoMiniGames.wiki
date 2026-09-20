# دليل المطور — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

توثّق هذه الصفحة Developer Guide في LeoMiniGames v0.7.0 بالتفصيل، وتجمع بين خطوات عملية للمستخدمين والمطورين والناشرين والمشرفين وبين قواعد التشغيل والحزم الدقيقة.

**هذه اللغة مدعومة في تطبيق v0.7.0.**

القاعدة الأساسية في v0.7.0 هي الحفاظ على المحتوى القديم المدعوم مع توجيه المحتوى الجديد إلى scoped host services و capability negotiation والتحقق الصريح.

قبل اعتبار أي تغيير مكتملاً يجب التحقق من سلوك runtime والموارد والترجمة والحفظ و lifecycle والإدخال والصوت ومسار حزم desktop/mobile المناسب.

## النطاق والهدف

> **العربية · v0.7.0 core documentation**

ينبغي لمطوري الألعاب/mod استخدام خدمات host بدلاً من إنشاء أنظمة مكررة للحفظ والثيم وi18n والصوت وlifecycle. تبقى الحزم القديمة صالحة ويمكن للحزم الحديثة إعلان متطلبات API/capability.

## مرتكزات عقد v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## المراجع التقنية المعتمدة

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## الصفحات الأساسية المرتبطة

- [الحزم و SDK](AR-Package-SDK)
- [الثيمات والترجمة](AR-Theme-Localization)
- [الحفظ ودورة الحياة](AR-Save-Lifecycle)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## ملخص العقد المترجم

في v0.7.0 تظل حزم RCC المدعومة من v0.5/v0.6 صالحة حتى عند غياب `api_version`، بينما تتفاوض الحزم الحديثة على `api_version` و`required_capabilities`. تستخدم حزم RCC الجديدة البادئة الداخلية `/` ويقوم المضيف بتركيبها تحت `qrc:/mods/<id>/`؛ أما تخطيط `/mods/<id>` التاريخي فلا يُقبل إلا إذا بقي namespace محصورًا بالكامل داخل الحزمة. يعمل QML الخارجي داخل `QQmlEngine` منفصل مع facades محددة للعبة؛ هذا يقلل الصلاحيات لكنه ليس process sandbox. حالة اللعب الدائمة مكانها `GameSave` والتفضيلات في `GameSettings`، ولا يمكن إنشاء ثقة Official/Verified/Native-L3 من `manifest.json` بل تأتي من بيانات YoungLion الموثوقة. الصوت والاهتزاز capabilities اختيارية ويجب أن تفشل بأمان.

## متطلبات الإصدار وضمان الجودة

قبل النشر يجب اختبار QML والموارد، وسلسلة `save → disk → reload → restore`، وسيناريوهات background/foreground والإغلاق المباشر بعد عملية مهمة، وتغيير اللغة/الثيم أثناء التشغيل، وتطابق placeholders، ومسارات mouse/keyboard على desktop وtouch/safe-area على mobile، وfallback للصوت/الاهتزاز، وRCC namespace وtrust metadata. نتائج CI والـvalidators والمحاكيات وcross-build أدلة مهمة لكنها لا تستبدل QA على جهاز حقيقي.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## سير العمل العملي

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## عقد v0.7.0 الدقيق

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


## التوافق وحالات الفشل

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

## قائمة تحقق الإصدار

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

> أسماء API ومفاتيح manifest وتنسيقات الملفات ودلالات trust مرجعها الأساسي هو مصدر المستودع. عند التعارض تكون أولوية عقد المصدر.

## صفحات ذات صلة

[Home](AR-Home) · [Getting Started](AR-Getting-Started) · [User Guide](AR-User-Guide) · [Architecture](AR-Architecture) · [Content System](AR-Content-System) · [Developer Guide](AR-Developer-Guide) · [Package & SDK](AR-Package-SDK) · [Host Services](AR-Host-Services) · [Plugin Levels](AR-Plugin-Levels) · [Theme & Localization](AR-Theme-Localization) · [Localization](AR-Localization) · [Save & Lifecycle](AR-Save-Lifecycle) · [Save System](AR-Save-System) · [Publisher Trust & Security](AR-Trust-Security) · [Security Model](AR-Security-Model) · [Build & Troubleshooting](AR-Build-Troubleshooting) · [Testing & QA](AR-Testing-QA) · [Licensing & Publishing](AR-Licensing-Publishing) · [FAQ](AR-FAQ) · [Version 0.7.0](AR-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Developer-Guide) · [🌐](Languages)
