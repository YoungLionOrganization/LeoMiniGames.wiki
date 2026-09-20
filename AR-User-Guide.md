# دليل المستخدم — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

توثّق هذه الصفحة User Guide في LeoMiniGames v0.7.0 بالتفصيل، وتجمع بين خطوات عملية للمستخدمين والمطورين والناشرين والمشرفين وبين قواعد التشغيل والحزم الدقيقة.

**هذه اللغة مدعومة في تطبيق v0.7.0.**

القاعدة الأساسية في v0.7.0 هي الحفاظ على المحتوى القديم المدعوم مع توجيه المحتوى الجديد إلى scoped host services و capability negotiation والتحقق الصريح.

قبل اعتبار أي تغيير مكتملاً يجب التحقق من سلوك runtime والموارد والترجمة والحفظ و lifecycle والإدخال والصوت ومسار حزم desktop/mobile المناسب.

## النطاق والهدف

> **العربية · v0.7.0 core documentation**

يشرح الدليل Library والمحتوى المثبت وحزم market والثيمات والإعدادات والعمل دون اتصال، ويفصل بين تفضيلات التطبيق وحالة اللعبة الدائمة.

## مرتكزات عقد v0.7.0

- **Library:** built-in + installed external content
- **Market:** catalog content is verified before activation
- **Themes:** exactly one active theme; runtime fallback exists
- **Settings:** application/game preferences are separate from gameplay saves
- **Offline:** built-in games and installed packages can work without continuous network access when their own features allow it

## المراجع التقنية المعتمدة

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)

## الصفحات الأساسية المرتبطة

- [البدء](AR-Getting-Started)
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

1. Select a game from Library and launch it.
2. Use Settings for language, audio and visual preferences.
3. Use Mods/Explore for reviewed external packages.
4. Use Theme Market to install/apply themes.
5. If a package fails, capture diagnostics with game ID/version and platform while removing secrets.

## عقد v0.7.0 الدقيق

Daily use of Library, games, mods, themes, settings, updates, local persistence and diagnostics without exposing internal developer-only concepts unnecessarily.

- Library presents built-in and installed content through a common host.
- Theme Market is separate from game/mod packages; only one active theme is applied at a time.
- Application settings and game progress are different persistence domains.
- Catalog packages are integrity-checked before installation.
- Developer-local RCC mounts are session-oriented and should not replace normal installed content.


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




## التوافق وحالات الفشل

- Removing app settings is not equivalent to deleting game saves.
- An Unverified package is not automatically malicious, but it lacks authoritative publisher verification.
- A CI artifact is not automatically signed/notarized for public distribution.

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

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`docs/THEMING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/THEMING.md)

> أسماء API ومفاتيح manifest وتنسيقات الملفات ودلالات trust مرجعها الأساسي هو مصدر المستودع. عند التعارض تكون أولوية عقد المصدر.

## صفحات ذات صلة

[Home](AR-Home) · [Getting Started](AR-Getting-Started) · [User Guide](AR-User-Guide) · [Architecture](AR-Architecture) · [Content System](AR-Content-System) · [Developer Guide](AR-Developer-Guide) · [Package & SDK](AR-Package-SDK) · [Host Services](AR-Host-Services) · [Plugin Levels](AR-Plugin-Levels) · [Theme & Localization](AR-Theme-Localization) · [Localization](AR-Localization) · [Save & Lifecycle](AR-Save-Lifecycle) · [Save System](AR-Save-System) · [Publisher Trust & Security](AR-Trust-Security) · [Security Model](AR-Security-Model) · [Build & Troubleshooting](AR-Build-Troubleshooting) · [Testing & QA](AR-Testing-QA) · [Licensing & Publishing](AR-Licensing-Publishing) · [FAQ](AR-FAQ) · [Version 0.7.0](AR-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-User-Guide) · [🌐](Languages)
