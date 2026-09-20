# עברית — LeoMiniGames Wiki

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

דף זה מתעד בפירוט את Home עבור LeoMiniGames v0.7.0 ומשלב שלבים מעשיים עם כללי runtime וחבילות מדויקים.

**התיעוד מלא בשפה זו, אך תמיכת השפה ביישום מתוכננת ואינה נטענת כתמיכה ב-v0.7.0.**

העיקרון המרכזי הוא לשמור על תוכן legacy נתמך ולהעביר תוכן חדש ל-scoped host services, capability negotiation ואימות מפורש.

לפני שהשינוי נחשב שלם יש לבדוק התנהגות runtime, משאבים, localization, persistence, lifecycle, input, audio ואריזת desktop/mobile המתאימה.

## היקף ומטרה

> **Planned documentation locale · v0.7.0**

שפה זו הוכנה להרחבת תיעוד עתידית. LeoMiniGames v0.7.0 עדיין אינו מציג אותה כשפת אפליקציה נתמכת.

This page exists so the wiki naming scheme and future translation workflow do not need to be redesigned later. Until application/runtime support is added and validated, use the current supported-language documentation or the canonical English technical reference.

- [English documentation](EN-Home)
- [Languages and coverage](Languages)
- [Translation guide](Translation-Guide)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## סיכום חוזה מקומי

ב־v0.7.0 חבילות RCC נתמכות מ־v0.5/v0.6 נשארות תקפות גם בלי `api_version`; חבילות מודרניות מנהלות משא ומתן על `api_version` ו־`required_capabilities`. חבילות RCC חדשות משתמשות ב־prefix פנימי `/` ומותקנות תחת `qrc:/mods/<id>/`; המבנה ההיסטורי `/mods/<id>` מתקבל רק כאשר ה־namespace תחום כולו בתוך החבילה. QML חיצוני רץ בתוך `QQmlEngine` נפרד עם facades מוגבלים למשחק; הדבר מצמצם הרשאות אך אינו process sandbox. מצב משחק מתמשך שייך ל־`GameSave`, העדפות ל־`GameSettings`, ואמון Official/Verified/Native-L3 מגיע מ־metadata סמכותי של YoungLion ולא מ־`manifest.json`. Audio ו־haptics הם capabilities אופציונליים וחייבים להיכשל בצורה בטוחה.

## דרישות הפצה ו-QA

לפני פרסום יש לבדוק QML/resources, את השרשרת `save → disk → reload → restore`, background/foreground וסגירה מיידית אחרי פעולה חשובה, החלפת שפה/ערכת נושא בזמן ריצה, placeholder parity, desktop mouse/keyboard ו־mobile touch/safe-area, fallback של audio/haptics, RCC namespace ו־trust metadata. CI, validators סטטיים, simulators ו־cross-build הם ראיות, אך אינם מחליפים QA על מכשיר אמיתי.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## תהליך עבודה מעשי

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## חוזה v0.7.0 מדויק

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




## תאימות ומקרי כשל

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

## רשימת בדיקות לשחרור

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

> שמות API, מפתחות manifest, פורמטי קבצים ו-trust semantics מוגדרים באופן קנוני ב-source של repository. במקרה של סתירה, source contract גובר.

## דפים קשורים

[Home](HE-Home) · [Getting Started](HE-Getting-Started) · [User Guide](HE-User-Guide) · [Architecture](HE-Architecture) · [Content System](HE-Content-System) · [Developer Guide](HE-Developer-Guide) · [Package & SDK](HE-Package-SDK) · [Host Services](HE-Host-Services) · [Plugin Levels](HE-Plugin-Levels) · [Theme & Localization](HE-Theme-Localization) · [Localization](HE-Localization) · [Save & Lifecycle](HE-Save-Lifecycle) · [Save System](HE-Save-System) · [Publisher Trust & Security](HE-Trust-Security) · [Security Model](HE-Security-Model) · [Build & Troubleshooting](HE-Build-Troubleshooting) · [Testing & QA](HE-Testing-QA) · [Licensing & Publishing](HE-Licensing-Publishing) · [FAQ](HE-FAQ) · [Version 0.7.0](HE-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
