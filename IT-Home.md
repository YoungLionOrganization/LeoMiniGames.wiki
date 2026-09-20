# Home — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Questa pagina documenta in dettaglio Home per LeoMiniGames v0.7.0. Combina passaggi pratici per utenti, sviluppatori, publisher e maintainer con le regole esatte di runtime e pacchetto.

**Questa lingua è supportata dall’applicazione v0.7.0.**

La regola principale di v0.7.0 è preservare i contenuti legacy supportati mentre i nuovi contenuti adottano servizi host con scope, capability negotiation e validazione esplicita.

Prima di considerare completa una modifica occorre verificare comportamento runtime, risorse, localizzazione, persistenza, lifecycle, input, audio e relativo percorso di packaging desktop/mobile.

## Ambito e scopo

> **Italiano · v0.7.0 core documentation**

LeoMiniGames è un launcher, runtime ed ecosistema modulare di minigiochi basato su Qt 6 / Qt Quick. Questo portale raccoglie la documentazione v0.7.0 per utenti, sviluppatori e riferimento tecnico.

## Pagine principali correlate

- [Per iniziare](IT-Getting-Started)
- [Guida utente](IT-User-Guide)
- [Architettura](IT-Architecture)
- [Guida sviluppatore](IT-Developer-Guide)
- [Pacchetti e SDK](IT-Package-SDK)
- [Temi e localizzazione](IT-Theme-Localization)
- [Salvataggio e ciclo di vita](IT-Save-Lifecycle)
- [Fiducia e sicurezza](IT-Trust-Security)
- [Build e risoluzione problemi](IT-Build-Troubleshooting)
- [FAQ](IT-FAQ)
- [v0.7.0](IT-Version-0.7.0)

## Stato traduzione

Core-page coverage: **complete for the current v0.7.0 application locale set**. Deep API/ABI specifications remain canonical in English so exact contracts do not drift between translations. Native-speaker review is still welcome for wording improvements.

## Riferimenti tecnici canonici

- [English canonical technical home](EN-Home)
- [Documentation map](Documentation-Map)

## Pagine principali correlate

- [Per iniziare](IT-Getting-Started)
- [Guida utente](IT-User-Guide)
- [Guida sviluppatore](IT-Developer-Guide)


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

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## Contratto esatto v0.7.0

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




## Compatibilità e casi di errore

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

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)

> Nomi API, chiavi manifest, formati file e semantica di trust sono canonici nel codice sorgente del repository. In caso di conflitto prevale il contratto sorgente.

## Pagine correlate

[Home](IT-Home) · [Getting Started](IT-Getting-Started) · [User Guide](IT-User-Guide) · [Architecture](IT-Architecture) · [Content System](IT-Content-System) · [Developer Guide](IT-Developer-Guide) · [Package & SDK](IT-Package-SDK) · [Host Services](IT-Host-Services) · [Plugin Levels](IT-Plugin-Levels) · [Theme & Localization](IT-Theme-Localization) · [Localization](IT-Localization) · [Save & Lifecycle](IT-Save-Lifecycle) · [Save System](IT-Save-System) · [Publisher Trust & Security](IT-Trust-Security) · [Security Model](IT-Security-Model) · [Build & Troubleshooting](IT-Build-Troubleshooting) · [Testing & QA](IT-Testing-QA) · [Licensing & Publishing](IT-Licensing-Publishing) · [FAQ](IT-FAQ) · [Version 0.7.0](IT-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
