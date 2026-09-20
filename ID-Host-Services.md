# Host Services — Bahasa Indonesia — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Halaman ini mendokumentasikan Host Services untuk LeoMiniGames v0.7.0 secara rinci. Langkah praktis untuk pengguna, pengembang, penerbit, dan maintainer digabungkan dengan aturan runtime dan paket yang tepat.

**Bahasa ini didukung oleh aplikasi v0.7.0.**

Aturan utama v0.7.0 adalah mempertahankan konten legacy yang didukung sambil mengarahkan konten baru ke scoped host services, capability negotiation, dan validasi eksplisit.

Sebelum perubahan dianggap selesai, validasi perilaku runtime, resource, lokalisasi, persistensi, lifecycle, input, audio, dan jalur packaging desktop/mobile yang relevan.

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

1. Acquire services from the game context; do not discover host internals dynamically.
2. Probe capability or handle no-op behavior for optional features.
3. Keep persistent state in the correct service domain.
4. React to lifecycle events and force durable save at background/close boundaries.
5. Use semantic input/actions rather than per-layout key assumptions.

## Kontrak v0.7.0 yang tepat

The game-facing service surface: theme, i18n, save, settings, audio, haptics, input, lifecycle, stats, achievements, resources, logging, events, random and clock.

- GameTheme exposes semantic presentation tokens.
- GameI18n resolves locale fallback and runtime language changes.
- GameSave provides game-state persistence; GameSettings is preference-only.
- GameAudio/Haptics fail safely when a backend/capability is unavailable.
- GameInput centralizes actions and physical keyboard handling.
- `Lifecycle` provides pause/resume/background/foreground/save/close boundaries.
- GameResources and GameLogger are package-scoped.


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
GameTheme      semantic theme tokens/surfaces
GameI18n       text + locale fallback
GameSave       durable gameplay state
GameSettings   per-game preferences
GameAudio      SFX/music groups
Haptics        optional tactile feedback
GameInput      actions and analog values
Lifecycle      pause/resume/background/save/close
GameStats      bounded counters/scores
Achievements   unlock/progress state
GameResources  package-scoped resource lookup
GameLogger     scoped diagnostics
GameRandom     deterministic PRNG
GameClock      lifecycle-friendly monotonic clock
GameEvents     local in-game event bus
```


## Kompatibilitas dan kondisi gagal

- Legacy names are facades, not raw host objects.
- GameEvents is local to one game, not a cross-plugin message bus.
- GameRandom state must be saved when deterministic continuation matters.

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

- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)
- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

> Nama API, kunci manifest, format file, dan semantik trust bersifat kanonik di source repository. Jika terjadi konflik, kontrak source yang berlaku.

## Halaman terkait

[Home](ID-Home) · [Getting Started](ID-Getting-Started) · [User Guide](ID-User-Guide) · [Architecture](ID-Architecture) · [Content System](ID-Content-System) · [Developer Guide](ID-Developer-Guide) · [Package & SDK](ID-Package-SDK) · [Host Services](ID-Host-Services) · [Plugin Levels](ID-Plugin-Levels) · [Theme & Localization](ID-Theme-Localization) · [Localization](ID-Localization) · [Save & Lifecycle](ID-Save-Lifecycle) · [Save System](ID-Save-System) · [Publisher Trust & Security](ID-Trust-Security) · [Security Model](ID-Security-Model) · [Build & Troubleshooting](ID-Build-Troubleshooting) · [Testing & QA](ID-Testing-QA) · [Licensing & Publishing](ID-Licensing-Publishing) · [FAQ](ID-FAQ) · [Version 0.7.0](ID-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Host-Services) · [🌐](Languages)
