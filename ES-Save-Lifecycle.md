# Guardado y ciclo de vida — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Esta página documenta en detalle Save & Lifecycle para LeoMiniGames v0.7.0. Combina pasos prácticos para usuarios, desarrolladores, publicadores y mantenedores con las reglas exactas de ejecución y empaquetado.

**Este idioma está soportado por la aplicación v0.7.0.**

La regla principal de v0.7.0 es conservar el contenido heredado compatible mientras el contenido nuevo usa servicios del host con alcance, negociación de capacidades y validación explícita.

Antes de considerar un cambio terminado deben verificarse el comportamiento en ejecución, recursos, localización, persistencia, ciclo de vida, entrada, audio y empaquetado de escritorio/móvil.

## Alcance y objetivo

> **Español · v0.7.0 core documentation**

El progreso se guarda con GameSave, no con QSettings. v0.7 usa CBOR limitado, checksum SHA-256, escritura atómica, copia de seguridad, migraciones ordenadas y guardado forzado en límites del ciclo de vida.

## Puntos contractuales de v0.7.0

- **Save format:** .lmgsave
- **Payload:** CBOR map
- **Integrity:** `SHA-256`
- **Atomic write:** `QSaveFile`
- **Backup:** .bak
- **Namespace:** saves/<gameId>/
- **Migration:** ordered registered schema migrations
- **Durability:** background/close/quit paths use force-save safety commits

## Referencias técnicas canónicas

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

## Páginas principales relacionadas

- [Guía para desarrolladores](ES-Developer-Guide)
- [Confianza y seguridad](ES-Trust-Security)
- [Preguntas frecuentes](ES-FAQ)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Resumen localizado del contrato

En v0.7.0, los paquetes RCC v0.5/v0.6 compatibles siguen siendo válidos aunque no declaren `api_version`; los paquetes modernos negocian `api_version` y `required_capabilities`. Los RCC nuevos usan el prefijo interno `/` y el host los monta en `qrc:/mods/<id>/`; el layout histórico `/mods/<id>` solo se acepta si el namespace queda totalmente contenido. El QML externo se ejecuta en un `QQmlEngine` separado con facades limitadas al juego; esto reduce privilegios, pero no es un sandbox de proceso. El estado persistente usa `GameSave`, las preferencias `GameSettings`, y la confianza Official/Verified/Native-L3 procede de metadatos autoritativos de YoungLion, no de `manifest.json`. Audio y hápticos son capacidades opcionales y deben fallar de forma segura.

## Expectativas de publicación y QA

Antes de publicar, hay que verificar parseo QML y recursos, `save → disk → reload → restore`, background/foreground y cierre inmediato tras operaciones importantes, cambio de idioma/tema en runtime, paridad de placeholders, rutas de ratón/teclado desktop y touch/safe-area móvil, fallback de audio/hápticos, namespace RCC y metadatos de confianza. CI, validadores estáticos, simuladores y cross-builds aportan evidencia, pero no sustituyen QA en dispositivos reales.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Flujo de trabajo práctico

1. List every persistent field.
2. Write through GameSave and test disk reload.
3. Register migrations before loading older save versions.
4. Force save after important transactions and lifecycle boundaries.
5. For offline progress, compute with local variables then apply the result to UI once.

## Contrato exacto de v0.7.0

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




## Compatibilidad y casos de fallo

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

- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

> Los nombres de API, claves de manifest, formatos de archivo y semántica de confianza son canónicos en el código fuente del repositorio. En caso de conflicto prevalece el contrato fuente.

## Páginas relacionadas

[Home](ES-Home) · [Getting Started](ES-Getting-Started) · [User Guide](ES-User-Guide) · [Architecture](ES-Architecture) · [Content System](ES-Content-System) · [Developer Guide](ES-Developer-Guide) · [Package & SDK](ES-Package-SDK) · [Host Services](ES-Host-Services) · [Plugin Levels](ES-Plugin-Levels) · [Theme & Localization](ES-Theme-Localization) · [Localization](ES-Localization) · [Save & Lifecycle](ES-Save-Lifecycle) · [Save System](ES-Save-System) · [Publisher Trust & Security](ES-Trust-Security) · [Security Model](ES-Security-Model) · [Build & Troubleshooting](ES-Build-Troubleshooting) · [Testing & QA](ES-Testing-QA) · [Licensing & Publishing](ES-Licensing-Publishing) · [FAQ](ES-FAQ) · [Version 0.7.0](ES-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Save-Lifecycle) · [🌐](Languages)
