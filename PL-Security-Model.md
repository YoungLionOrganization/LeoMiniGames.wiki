# Security Model — Polski — LeoMiniGames v0.7.0

> **Polski · LeoMiniGames v0.7.0 · runtime supported**

Ta strona szczegółowo opisuje Security Model w LeoMiniGames v0.7.0. Łączy praktyczne kroki dla użytkowników, programistów, wydawców i opiekunów z dokładnymi regułami runtime i pakietów.

**Ten język jest obsługiwany przez aplikację v0.7.0.**

Główna zasada v0.7.0 to zachowanie wspieranej zawartości legacy przy jednoczesnym kierowaniu nowej zawartości do usług hosta o ograniczonym zakresie, negocjacji capabilities i jawnej walidacji.

Przed uznaniem zmiany za zakończoną należy sprawdzić zachowanie runtime, zasoby, lokalizację, trwałość danych, lifecycle, wejście, audio i odpowiednią ścieżkę pakowania desktop/mobile.

## Zakres i cel

Detailed threat boundaries for RCC namespaces, external QML, network, native plugins, save/state, audio and diagnostics.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktyczny przepływ pracy

1. Identify the trust boundary being crossed.
2. Validate untrusted metadata before using it for paths, URLs or authority.
3. Keep host-global mutation behind scoped facades.
4. Fail closed for malformed identity, namespace or save metadata.
5. Redact secrets from diagnostics/security reports.

## Dokładny kontrakt v0.7.0

Detailed threat boundaries for RCC namespaces, external QML, network, native plugins, save/state, audio and diagnostics.

- RCC ID, entry path, namespace, size and integrity are checked before mount.
- Modern external network access requires declared network/network.https capability.
- Legacy network behavior is retained only for installed legacy packages as a compatibility concession.
- Audio is package-scoped; arbitrary filesystem/network audio is not part of the external API.
- Save/stat/achievement storage is bounded to reduce disk/memory abuse.
- Native trust snapshots and libraries are size/hash constrained.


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




## Zgodność i przypadki błędów

- Compatibility must not become privilege escalation.
- Do not describe a local trust snapshot as a remote cryptographic publisher signature.
- Do not claim process-level sandboxing where only engine-level isolation exists.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Lista kontrolna wydania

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

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> Nazwy API, klucze manifestu, formaty plików i semantyka zaufania są kanoniczne w kodzie źródłowym repozytorium. W razie konfliktu obowiązuje kontrakt źródłowy.

## Powiązane strony

[Home](PL-Home) · [Getting Started](PL-Getting-Started) · [User Guide](PL-User-Guide) · [Architecture](PL-Architecture) · [Content System](PL-Content-System) · [Developer Guide](PL-Developer-Guide) · [Package & SDK](PL-Package-SDK) · [Host Services](PL-Host-Services) · [Plugin Levels](PL-Plugin-Levels) · [Theme & Localization](PL-Theme-Localization) · [Localization](PL-Localization) · [Save & Lifecycle](PL-Save-Lifecycle) · [Save System](PL-Save-System) · [Publisher Trust & Security](PL-Trust-Security) · [Security Model](PL-Security-Model) · [Build & Troubleshooting](PL-Build-Troubleshooting) · [Testing & QA](PL-Testing-QA) · [Licensing & Publishing](PL-Licensing-Publishing) · [FAQ](PL-FAQ) · [Version 0.7.0](PL-Version-0.7.0)
