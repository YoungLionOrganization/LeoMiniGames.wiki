# FAQ — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Halaman ini mendokumentasikan FAQ untuk LeoMiniGames v0.7.0 secara rinci. Langkah praktis untuk pengguna, pengembang, penerbit, dan maintainer digabungkan dengan aturan runtime dan paket yang tepat.

**Bahasa ini didukung oleh aplikasi v0.7.0.**

Aturan utama v0.7.0 adalah mempertahankan konten legacy yang didukung sambil mengarahkan konten baru ke scoped host services, capability negotiation, dan validasi eksplisit.

Sebelum perubahan dianggap selesai, validasi perilaku runtime, resource, lokalisasi, persistensi, lifecycle, input, audio, dan jalur packaging desktop/mobile yang relevan.

## Cakupan dan tujuan

> **Bahasa Indonesia · v0.7.0 core documentation**

FAQ ini menjawab pertanyaan umum tentang kompatibilitas, save, tema, trust, audio, paket, dan validation v0.7.0.

## Jangkar kontrak v0.7.0

- **Old RCC packages:** supported v0.5/v0.6 packages are not rejected only for missing v0.7 metadata
- **Two theme engines?:** No — content should consume host theme services
- **Save in QSettings?:** No — gameplay state uses GameSave; preferences use GameSettings/QSettings
- **Can a manifest claim Verified/L3?:** `No`
- **Does static validation prove device behavior?:** `No`
- **Can Qt Multimedia failure crash the game?:** It should fail safely; audio is capability-probed

## Referensi teknis kanonis

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## Halaman inti terkait

- [Panduan pengguna](ID-User-Guide)
- [Panduan pengembang](ID-Developer-Guide)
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

1. Start with the localized answer.
2. Open the linked detailed page for implementation.
3. For exact identifiers or security semantics, consult the canonical source reference.
4. If behavior differs at runtime, capture version/platform/package diagnostics and report the reproducible case.

## Kontrak v0.7.0 yang tepat

Short answers to recurring questions about packages, levels, save/settings, themes, languages, publisher trust, platform support and releases.

- rcc-v1 remains the normal package format.
- Missing api_version identifies supported legacy behavior rather than automatic rejection.
- GameSave is for gameplay state; GameSettings is for preferences.
- Level 2 is sufficient for many substantial 2D games.
- Themes cannot execute code or alter gameplay rules.
- Manifest claims cannot self-grant Official/Verified/Native trust.
- CI coverage is not the same as real-device verification.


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

- Do not rely on outdated screenshots or old private APIs.
- Do not treat a documentation translation as a license or security authorization.
- Do not assume every future language listed in the wiki ships in v0.7.0.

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

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)

> Nama API, kunci manifest, format file, dan semantik trust bersifat kanonik di source repository. Jika terjadi konflik, kontrak source yang berlaku.

## Halaman terkait

[Home](ID-Home) · [Getting Started](ID-Getting-Started) · [User Guide](ID-User-Guide) · [Architecture](ID-Architecture) · [Content System](ID-Content-System) · [Developer Guide](ID-Developer-Guide) · [Package & SDK](ID-Package-SDK) · [Host Services](ID-Host-Services) · [Plugin Levels](ID-Plugin-Levels) · [Theme & Localization](ID-Theme-Localization) · [Localization](ID-Localization) · [Save & Lifecycle](ID-Save-Lifecycle) · [Save System](ID-Save-System) · [Publisher Trust & Security](ID-Trust-Security) · [Security Model](ID-Security-Model) · [Build & Troubleshooting](ID-Build-Troubleshooting) · [Testing & QA](ID-Testing-QA) · [Licensing & Publishing](ID-Licensing-Publishing) · [FAQ](ID-FAQ) · [Version 0.7.0](ID-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-FAQ) · [🌐](Languages)
