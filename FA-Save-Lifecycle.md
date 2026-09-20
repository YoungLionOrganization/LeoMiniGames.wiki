# ذخیره و چرخه‌عمر — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

این صفحه Save & Lifecycle را برای LeoMiniGames v0.7.0 به‌صورت کامل توضیح می‌دهد و مراحل عملی کاربران، توسعه‌دهندگان، ناشران و نگه‌دارندگان را با قواعد دقیق runtime و package ترکیب می‌کند.

**این زبان در برنامه v0.7.0 پشتیبانی می‌شود.**

اصل اصلی در v0.7.0 حفظ محتوای legacy پشتیبانی‌شده و هدایت محتوای جدید به scoped host services، capability negotiation و اعتبارسنجی صریح است.

پیش از کامل دانستن تغییر باید رفتار runtime، منابع، localization، persistence، lifecycle، input، audio و مسیر بسته‌بندی desktop/mobile مربوطه بررسی شود.

## دامنه و هدف

> **فارسی · v0.7.0 core documentation**

وضعیت بازی با GameSave ذخیره می‌شود نه QSettings. v0.7 از CBOR محدود، SHA-256، atomic write، backup، migration مرتب و forced save در مرزهای lifecycle استفاده می‌کند.

## نقاط ثابت قرارداد v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## مرجع فنی کانونی

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## صفحه‌های اصلی مرتبط

- [راهنمای توسعه‌دهنده](FA-Developer-Guide)
- [اعتماد و امنیت](FA-Trust-Security)
- [پرسش‌های متداول](FA-FAQ)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## خلاصهٔ بومی‌سازی‌شدهٔ قرارداد

در v0.7.0 بسته‌های RCC پشتیبانی‌شدهٔ v0.5/v0.6 حتی بدون `api_version` معتبر می‌مانند؛ بسته‌های جدید `api_version` و `required_capabilities` را مذاکره می‌کنند. RCC جدید از پیشوند داخلی `/` استفاده می‌کند و زیر `qrc:/mods/<id>/` mount می‌شود؛ ساختار تاریخی `/mods/<id>` فقط وقتی پذیرفته می‌شود که namespace کاملاً محدود به بسته باشد. QML خارجی در یک `QQmlEngine` جدا با facadeهای محدود به بازی اجرا می‌شود؛ این کار سطح دسترسی را کم می‌کند اما process sandbox نیست. وضعیت پایدار بازی در `GameSave`، تنظیمات در `GameSettings` و اعتماد Official/Verified/Native-L3 فقط از metadata معتبر YoungLion می‌آید، نه از `manifest.json`. Audio و haptics قابلیت‌های اختیاری‌اند و باید در خطا به‌صورت امن از کار بیفتند.

## انتظارات انتشار و QA

پیش از انتشار، parsing و resourceهای QML، زنجیرهٔ `save → disk → reload → restore`، background/foreground و بسته‌شدن فوری پس از عملیات مهم، تغییر زبان/تم در runtime، parity placeholderها، mouse/keyboard دسکتاپ و touch/safe-area موبایل، fallback صوت/haptics، RCC namespace و trust metadata را آزمایش کنید. CI، validatorهای ایستا، simulator و cross-build شواهد هستند اما جای QA روی دستگاه واقعی را نمی‌گیرند.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## گردش کار عملی

1. List every persistent field.
2. Write through GameSave and test disk reload.
3. Register migrations before loading older save versions.
4. Force save after important transactions and lifecycle boundaries.
5. For offline progress, compute with local variables then apply the result to UI once.

## قرارداد دقیق v0.7.0

Durable state across autosave, important actions, background/foreground, close/unload and offline progression without mixing settings and save data.

- Settings and gameplay state are intentionally separate domains.
- GameSave uses atomic primary writes and backup recovery.
- Background/close/quit are durability boundaries and use forced-save paths.
- Schema migrations must be explicit and ordered.
- Offline progression should calculate elapsed real time in batches rather than thousands of QML property updates.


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




## سازگاری و حالت‌های خطا

- A recent autosave optimization must not skip a just-completed transaction.
- Do not store nested mutable progress only in QSettings.
- Do not silently relabel an old save when a required migration is missing.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## چک‌لیست انتشار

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
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

> نام‌های API، کلیدهای manifest، قالب فایل و معنای trust در source مخزن مرجع هستند. در صورت تعارض، قرارداد source اولویت دارد.

## صفحه‌های مرتبط

[Home](FA-Home) · [Getting Started](FA-Getting-Started) · [User Guide](FA-User-Guide) · [Architecture](FA-Architecture) · [Content System](FA-Content-System) · [Developer Guide](FA-Developer-Guide) · [Package & SDK](FA-Package-SDK) · [Host Services](FA-Host-Services) · [Plugin Levels](FA-Plugin-Levels) · [Theme & Localization](FA-Theme-Localization) · [Localization](FA-Localization) · [Save & Lifecycle](FA-Save-Lifecycle) · [Save System](FA-Save-System) · [Publisher Trust & Security](FA-Trust-Security) · [Security Model](FA-Security-Model) · [Build & Troubleshooting](FA-Build-Troubleshooting) · [Testing & QA](FA-Testing-QA) · [Licensing & Publishing](FA-Licensing-Publishing) · [FAQ](FA-FAQ) · [Version 0.7.0](FA-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Save-Lifecycle) · [🌐](Languages)
