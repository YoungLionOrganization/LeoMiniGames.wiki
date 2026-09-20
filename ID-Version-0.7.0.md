# v0.7.0 — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Halaman ini mendokumentasikan Version 0.7.0 untuk LeoMiniGames v0.7.0 secara rinci. Langkah praktis untuk pengguna, pengembang, penerbit, dan maintainer digabungkan dengan aturan runtime dan paket yang tepat.

**Bahasa ini didukung oleh aplikasi v0.7.0.**

Aturan utama v0.7.0 adalah mempertahankan konten legacy yang didukung sambil mengarahkan konten baru ke scoped host services, capability negotiation, dan validasi eksplisit.

Sebelum perubahan dianggap selesai, validasi perilaku runtime, resource, lokalisasi, persistensi, lifecycle, input, audio, dan jalur packaging desktop/mobile yang relevan.

## Cakupan dan tujuan

> **Bahasa Indonesia · v0.7.0 core documentation**

v0.7.0 adalah rilis security/SDK yang memprioritaskan kompatibilitas: RCC v0.5/v0.6 yang didukung tetap bekerja sambil menambahkan scoped services, trust boundary yang lebih kuat, persistence, dan negosiasi modern.

## Jangkar kontrak v0.7.0

- **Release focus:** compatibility-first security and SDK upgrade
- **Legacy packages:** preserved through scoped adapters and contained legacy mount support
- **Modern packages:** explicit API/capability negotiation
- **Persistence:** forced lifecycle saves + atomic checked save format
- **Security:** scoped external QML services + authoritative publisher trust
- **Developer tooling:** Developer Lab + diagnostics + session RCC validation

## Referensi teknis kanonis

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)

## Halaman inti terkait

- [Arsitektur](ID-Architecture)
- [Kepercayaan dan keamanan](ID-Trust-Security)
- [Build dan pemecahan masalah](ID-Build-Troubleshooting)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Ringkasan kontrak terlokalisasi

Pada v0.7.0, paket RCC v0.5/v0.6 yang didukung tetap valid walau tidak memiliki `api_version`; paket modern menegosiasikan `api_version` dan `required_capabilities`. RCC baru memakai prefix internal `/` dan dipasang di `qrc:/mods/<id>/`; layout historis `/mods/<id>` hanya diterima bila namespace sepenuhnya terkurung. QML eksternal berjalan pada `QQmlEngine` terpisah dengan facade yang dibatasi per game; ini mengurangi hak akses tetapi bukan process sandbox. State game persisten memakai `GameSave`, preferensi memakai `GameSettings`, dan trust Official/Verified/Native-L3 berasal dari metadata YoungLion yang otoritatif, bukan `manifest.json`. Audio dan haptics adalah capability opsional dan harus gagal dengan aman.

## Ekspektasi rilis dan QA

Sebelum publikasi, periksa parsing QML dan resource, `save → disk → reload → restore`, background/foreground serta penutupan segera setelah aksi penting, perubahan bahasa/tema saat runtime, parity placeholder, mouse/keyboard desktop dan touch/safe-area mobile, fallback audio/haptics, namespace RCC dan metadata trust. CI, validator statis, simulator dan cross-build adalah bukti, tetapi tidak menggantikan QA pada perangkat nyata.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Alur kerja praktis

1. Check the application/package version first.
2. Use v0.7.0 behavior when diagnosing v0.7.0 installs.
3. Document later behavior under a new version section/page.
4. Use migration notes when a later release changes an existing contract.

## Kontrak v0.7.0 yang tepat

Version-specific compatibility, security, SDK, build and documentation scope for LeoMiniGames v0.7.0.

- v0.7.0 is a compatibility-first security and SDK upgrade.
- Supported v0.5/v0.6 RCC packages remain valid through negotiation/adapters.
- New packages use explicit API/capability metadata and canonical RCC prefix /.
- Publisher trust is authoritative only from trusted YoungLion boundaries.
- Lifecycle force-save, scoped services, input portability and capability-aware audio are part of the v0.7.0 hardening work.
- Documentation statements on this page must not be silently changed to describe a future incompatible release.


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




## Kompatibilitas dan kondisi gagal

- Do not backport future guarantees into the v0.7.0 historical contract.
- Do not remove compatibility notes merely because new packages no longer need them.
- Do not call configured CI lanes physically verified without device evidence.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Daftar periksa rilis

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

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> Nama API, kunci manifest, format file, dan semantik trust bersifat kanonik di source repository. Jika terjadi konflik, kontrak source yang berlaku.

## Halaman terkait

[Home](ID-Home) · [Getting Started](ID-Getting-Started) · [User Guide](ID-User-Guide) · [Architecture](ID-Architecture) · [Content System](ID-Content-System) · [Developer Guide](ID-Developer-Guide) · [Package & SDK](ID-Package-SDK) · [Host Services](ID-Host-Services) · [Plugin Levels](ID-Plugin-Levels) · [Theme & Localization](ID-Theme-Localization) · [Localization](ID-Localization) · [Save & Lifecycle](ID-Save-Lifecycle) · [Save System](ID-Save-System) · [Publisher Trust & Security](ID-Trust-Security) · [Security Model](ID-Security-Model) · [Build & Troubleshooting](ID-Build-Troubleshooting) · [Testing & QA](ID-Testing-QA) · [Licensing & Publishing](ID-Licensing-Publishing) · [FAQ](ID-FAQ) · [Version 0.7.0](ID-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Version-0.7.0) · [🌐](Languages)
