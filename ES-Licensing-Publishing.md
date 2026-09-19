# Licensing & Publishing — Español — LeoMiniGames v0.7.0

> **Español · LeoMiniGames v0.7.0 · runtime supported**

Esta página documenta en detalle Licensing & Publishing para LeoMiniGames v0.7.0. Combina pasos prácticos para usuarios, desarrolladores, publicadores y mantenedores con las reglas exactas de ejecución y empaquetado.

**Este idioma está soportado por la aplicación v0.7.0.**

La regla principal de v0.7.0 es conservar el contenido heredado compatible mientras el contenido nuevo usa servicios del host con alcance, negociación de capacidades y validación explícita.

Antes de considerar un cambio terminado deben verificarse el comportamiento en ejecución, recursos, localización, persistencia, ciclo de vida, entrada, audio y empaquetado de escritorio/móvil.

## Alcance y objetivo

Separation of host/core license, SDK/package license, publisher platform terms and Native/L3 authorization.

<!-- LMG-WIKI-EXPANDED-V3 -->

## Flujo de trabajo práctico

1. Identify which component is being licensed: host, SDK, package or third-party dependency.
2. Include license metadata/file required by the package/publishing policy.
3. Do not claim Official/Verified status in local metadata.
4. Review redistribution/signing/store obligations for each platform.
5. Keep legal notices and third-party attributions in release artifacts.

## Contrato exacto de v0.7.0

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




## Compatibilidad y casos de fallo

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

## Lista de verificación de publicación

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

> Los nombres de API, claves de manifest, formatos de archivo y semántica de confianza son canónicos en el código fuente del repositorio. En caso de conflicto prevalece el contrato fuente.

## Páginas relacionadas

[Home](ES-Home) · [Getting Started](ES-Getting-Started) · [User Guide](ES-User-Guide) · [Architecture](ES-Architecture) · [Content System](ES-Content-System) · [Developer Guide](ES-Developer-Guide) · [Package & SDK](ES-Package-SDK) · [Host Services](ES-Host-Services) · [Plugin Levels](ES-Plugin-Levels) · [Theme & Localization](ES-Theme-Localization) · [Localization](ES-Localization) · [Save & Lifecycle](ES-Save-Lifecycle) · [Save System](ES-Save-System) · [Publisher Trust & Security](ES-Trust-Security) · [Security Model](ES-Security-Model) · [Build & Troubleshooting](ES-Build-Troubleshooting) · [Testing & QA](ES-Testing-QA) · [Licensing & Publishing](ES-Licensing-Publishing) · [FAQ](ES-FAQ) · [Version 0.7.0](ES-Version-0.7.0)
