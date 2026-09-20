# Pacchetti e SDK — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Questa pagina documenta in dettaglio Package & SDK per LeoMiniGames v0.7.0. Combina passaggi pratici per utenti, sviluppatori, publisher e maintainer con le regole esatte di runtime e pacchetto.

**Questa lingua è supportata dall’applicazione v0.7.0.**

La regola principale di v0.7.0 è preservare i contenuti legacy supportati mentre i nuovi contenuti adottano servizi host con scope, capability negotiation e validazione esplicita.

Prima di considerare completa una modifica occorre verificare comportamento runtime, risorse, localizzazione, persistenza, lifecycle, input, audio e relativo percorso di packaging desktop/mobile.

## Ambito e scopo

> **Italiano · v0.7.0 core documentation**

Giochi e mod scaricabili mantengono rcc-v1. I pacchetti moderni usano il prefisso canonico e metadati v0.7 opzionali; un manifest non può autoassegnarsi Verified, Official o Native/L3.

## Punti fermi del contratto v0.7.0

- **Package format:** `rcc-v1`
- **Canonical internal RCC prefix:** /
- **Runtime mount:** /mods/<id>
- **Entry:** safe relative path such as Main.qml
- **Schema:** schemas/plugin-manifest.schema.json
- **Modern negotiation:** api_version + required_capabilities
- **Level 3:** cannot be self-granted by manifest

## Riferimenti tecnici canonici

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)

## Pagine principali correlate

- [Guida sviluppatore](IT-Developer-Guide)
- [Architettura](IT-Architecture)
- [Fiducia e sicurezza](IT-Trust-Security)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Riepilogo localizzato del contratto

In v0.7.0 i pacchetti RCC v0.5/v0.6 supportati restano validi anche senza `api_version`; i pacchetti moderni negoziano `api_version` e `required_capabilities`. I nuovi RCC usano il prefisso interno `/` e vengono montati sotto `qrc:/mods/<id>/`; il layout storico `/mods/<id>` è accettato solo se il namespace resta completamente confinato. Il QML esterno gira in un `QQmlEngine` separato con facade limitate al gioco: riduce i privilegi ma non è una sandbox di processo. Lo stato persistente usa `GameSave`, le preferenze `GameSettings`, e la fiducia Official/Verified/Native-L3 proviene da metadati YoungLion autorevoli, non da `manifest.json`. Audio e haptics sono capacità opzionali e devono degradare in sicurezza.

## Aspettative di release e QA

Prima della pubblicazione verificare parsing QML e risorse, `save → disk → reload → restore`, background/foreground e chiusura immediata dopo operazioni importanti, cambio lingua/tema a runtime, parità dei placeholder, mouse/tastiera desktop e touch/safe-area mobile, fallback audio/haptics, namespace RCC e metadati di trust. CI, validatori statici, simulatori e cross-build sono prove utili, ma non sostituiscono il QA su dispositivo reale.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Flusso di lavoro pratico

1. Create Main.qml, manifest.json, assets and optional i18n/sfx files.
2. Use safe relative entry paths.
3. Compile with rcc -binary.
4. Inspect the package namespace and manifest before installation.
5. Test a clean install, update, rollback and removal path.

## Contratto esatto v0.7.0

RCC v1 package layout, manifest metadata, optional modern fields, resource namespace and SDK-facing authoring rules.

- The package format remains rcc-v1 for compatibility.
- Canonical internal RCC prefix is /; host mount becomes /mods/<id>.
- Legacy /mods/<id> prefixes are accepted only when fully namespace-contained.
- Modern fields include api_version, required_capabilities and optional save/settings/i18n metadata.
- schemas/plugin-manifest.schema.json is the machine-readable manifest schema.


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
RCC internal prefix: /
manifest.json
Main.qml
assets/
i18n/
sfx/

Runtime mount:
qrc:/mods/<id>/manifest.json
qrc:/mods/<id>/Main.qml
```

```bash
rcc -binary mod.qrc -o <id>-<version>.rcc
```


## Compatibilità e casi di errore

- Never bake unrelated host namespaces such as /themes into a game RCC.
- Do not reinterpret legacy generic capabilities as hard v0.7 requirements.
- Do not treat plugin_level in the manifest as trust evidence.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Checklist di rilascio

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

- [`docs/PLUGIN_FORMAT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_FORMAT.md)
- [`schemas/plugin-manifest.schema.json`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/schemas/plugin-manifest.schema.json)
- [`mod-sdk/README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/mod-sdk/README.md)

> Nomi API, chiavi manifest, formati file e semantica di trust sono canonici nel codice sorgente del repository. In caso di conflitto prevale il contratto sorgente.

## Pagine correlate

[Home](IT-Home) · [Getting Started](IT-Getting-Started) · [User Guide](IT-User-Guide) · [Architecture](IT-Architecture) · [Content System](IT-Content-System) · [Developer Guide](IT-Developer-Guide) · [Package & SDK](IT-Package-SDK) · [Host Services](IT-Host-Services) · [Plugin Levels](IT-Plugin-Levels) · [Theme & Localization](IT-Theme-Localization) · [Localization](IT-Localization) · [Save & Lifecycle](IT-Save-Lifecycle) · [Save System](IT-Save-System) · [Publisher Trust & Security](IT-Trust-Security) · [Security Model](IT-Security-Model) · [Build & Troubleshooting](IT-Build-Troubleshooting) · [Testing & QA](IT-Testing-QA) · [Licensing & Publishing](IT-Licensing-Publishing) · [FAQ](IT-FAQ) · [Version 0.7.0](IT-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Package-SDK) · [🌐](Languages)
