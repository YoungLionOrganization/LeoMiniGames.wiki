# Guida sviluppatore — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Questa pagina documenta in dettaglio Developer Guide per LeoMiniGames v0.7.0. Combina passaggi pratici per utenti, sviluppatori, publisher e maintainer con le regole esatte di runtime e pacchetto.

**Questa lingua è supportata dall’applicazione v0.7.0.**

La regola principale di v0.7.0 è preservare i contenuti legacy supportati mentre i nuovi contenuti adottano servizi host con scope, capability negotiation e validazione esplicita.

Prima di considerare completa una modifica occorre verificare comportamento runtime, risorse, localizzazione, persistenza, lifecycle, input, audio e relativo percorso di packaging desktop/mobile.

## Ambito e scopo

> **Italiano · v0.7.0 core documentation**

Gli autori dovrebbero usare i servizi host anziché creare sistemi paralleli per save, tema, i18n, audio o lifecycle. I pacchetti legacy restano validi; quelli moderni possono dichiarare requisiti API/capability.

## Punti fermi del contratto v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Riferimenti tecnici canonici

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Pagine principali correlate

- [Pacchetti e SDK](IT-Package-SDK)
- [Temi e localizzazione](IT-Theme-Localization)
- [Salvataggio e ciclo di vita](IT-Save-Lifecycle)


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

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## Contratto esatto v0.7.0

Authoring maintainable games/mods for v0.7.0 with Qt Quick, host services, compatibility discipline and cross-platform behavior.

- Use QtQuick/QtQuick.Controls; do not import the private LeoMiniGames QML module.
- Use GameSave for progress, GameSettings for preferences, GameStats/Achievements for counters and unlocks.
- Use Viewport and GameInput instead of assuming fixed geometry or keyboard layout.
- Use GameI18n and GameTheme rather than hardcoded user-visible strings and presentation values.
- Treat audio/haptics as capabilities that may be unavailable.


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


```qml
// Preferences only
GameSettings.setValue("difficulty", "hard")

// Gameplay state
GameSave.set("coins", coins)
GameSave.autosave()

// Localized text
text: GameI18n.text("shop.buy", "Buy")

// Semantic presentation
color: GameTheme.color("alias.text.primary")
```


## Compatibilità e casi di errore

- Do not store coins/levels/inventory in QSettings.
- Do not assume Component.onCompleted has final viewport dimensions.
- Do not rely on arbitrary filesystem access from external QML.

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

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

> Nomi API, chiavi manifest, formati file e semantica di trust sono canonici nel codice sorgente del repository. In caso di conflitto prevale il contratto sorgente.

## Pagine correlate

[Home](IT-Home) · [Getting Started](IT-Getting-Started) · [User Guide](IT-User-Guide) · [Architecture](IT-Architecture) · [Content System](IT-Content-System) · [Developer Guide](IT-Developer-Guide) · [Package & SDK](IT-Package-SDK) · [Host Services](IT-Host-Services) · [Plugin Levels](IT-Plugin-Levels) · [Theme & Localization](IT-Theme-Localization) · [Localization](IT-Localization) · [Save & Lifecycle](IT-Save-Lifecycle) · [Save System](IT-Save-System) · [Publisher Trust & Security](IT-Trust-Security) · [Security Model](IT-Security-Model) · [Build & Troubleshooting](IT-Build-Troubleshooting) · [Testing & QA](IT-Testing-QA) · [Licensing & Publishing](IT-Licensing-Publishing) · [FAQ](IT-FAQ) · [Version 0.7.0](IT-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Developer-Guide) · [🌐](Languages)
