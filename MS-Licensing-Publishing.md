# Licensing & Publishing — Bahasa Melayu — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Halaman ini mendokumenkan Licensing & Publishing untuk LeoMiniGames v0.7.0 secara terperinci serta menggabungkan langkah praktikal dengan peraturan runtime dan pakej yang tepat.

**Dokumentasi lengkap dalam bahasa ini, tetapi sokongan bahasa aplikasi masih dirancang dan tidak dinyatakan sebagai disokong dalam v0.7.0.**

Prinsip utama ialah mengekalkan kandungan legacy yang disokong sambil menggunakan scoped host services, capability negotiation dan validasi jelas untuk kandungan baharu.

Sebelum perubahan dianggap selesai, semak tingkah laku runtime, resources, localization, persistence, lifecycle, input, audio dan laluan packaging desktop/mobile berkaitan.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Ringkasan kontrak setempat

Dalam v0.7.0, pakej RCC v0.5/v0.6 yang disokong kekal sah walaupun tanpa `api_version`; pakej moden merunding `api_version` dan `required_capabilities`. RCC baharu menggunakan prefix dalaman `/` dan host memasangnya di `qrc:/mods/<id>/`; susun atur sejarah `/mods/<id>` hanya diterima jika namespace kekal sepenuhnya dalam pakej. QML luaran berjalan dalam `QQmlEngine` berasingan dengan facade khusus permainan; ini mengurangkan keistimewaan tetapi bukan process sandbox. Keadaan permainan kekal menggunakan `GameSave`, pilihan menggunakan `GameSettings`, dan trust Official/Verified/Native-L3 datang daripada metadata YoungLion yang berautoriti, bukan `manifest.json`. Audio dan haptics ialah capability pilihan dan mesti gagal dengan selamat.

## Jangkaan release dan QA

Sebelum penerbitan, sahkan QML/resources, `save → disk → reload → restore`, background/foreground dan penutupan segera selepas tindakan penting, pertukaran bahasa/tema semasa runtime, placeholder parity, desktop mouse/keyboard dan mobile touch/safe-area, fallback audio/haptics, RCC namespace dan trust metadata. CI, validator statik, simulator dan cross-build ialah bukti tetapi tidak menggantikan QA pada peranti sebenar.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Aliran kerja praktikal

1. Identify which component is being licensed: host, SDK, package or third-party dependency.
2. Include license metadata/file required by the package/publishing policy.
3. Do not claim Official/Verified status in local metadata.
4. Review redistribution/signing/store obligations for each platform.
5. Keep legal notices and third-party attributions in release artifacts.

## Kontrak v0.7.0 tepat

Separation of host/core license, SDK/package license, publisher platform terms and Native/L3 authorization.

- LeoMiniGames host/core uses LicenseRef-LMG-SAPEL-1.0 in the current source-available line.
- Independent Publisher Package licensing is separate from host licensing.
- Publishing through YoungLion is governed by publisher/developer terms in addition to copyright license.
- Native/L3 permission is a trust/review decision and is not granted by a license field.
- Third-party obligations, Qt LGPL compliance and notices remain relevant to distribution.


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

- Do not assume source-available means OSI Open Source.
- Do not use a package license to imply marketplace acceptance.
- Do not remove third-party license notices from deployed artifacts.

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

- [`LICENSE`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/LICENSE)
- [`docs/DEVELOPER_LICENSING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_LICENSING.md)
- [`docs/NATIVE_L3_PUBLISHER_ADDENDUM_1.0.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/NATIVE_L3_PUBLISHER_ADDENDUM_1.0.md)

> Nama API, manifest keys, file formats dan trust semantics adalah kanonik dalam repository source. Jika berlaku konflik, source contract diutamakan.

## Halaman berkaitan

[Home](MS-Home) · [Getting Started](MS-Getting-Started) · [User Guide](MS-User-Guide) · [Architecture](MS-Architecture) · [Content System](MS-Content-System) · [Developer Guide](MS-Developer-Guide) · [Package & SDK](MS-Package-SDK) · [Host Services](MS-Host-Services) · [Plugin Levels](MS-Plugin-Levels) · [Theme & Localization](MS-Theme-Localization) · [Localization](MS-Localization) · [Save & Lifecycle](MS-Save-Lifecycle) · [Save System](MS-Save-System) · [Publisher Trust & Security](MS-Trust-Security) · [Security Model](MS-Security-Model) · [Build & Troubleshooting](MS-Build-Troubleshooting) · [Testing & QA](MS-Testing-QA) · [Licensing & Publishing](MS-Licensing-Publishing) · [FAQ](MS-FAQ) · [Version 0.7.0](MS-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Licensing-Publishing) · [🌐](Languages)
