# Startseite — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Diese Seite dokumentiert Home für LeoMiniGames v0.7.0 ausführlich. Sie verbindet praktische Schritte für Benutzer, Entwickler, Publisher und Maintainer mit den verbindlichen Laufzeit- und Paketregeln.

**Diese Sprache wird von der v0.7.0-Anwendung unterstützt.**

Die zentrale Regel in v0.7.0 ist, unterstützte Legacy-Inhalte nicht zu brechen und neue Inhalte auf gescopte Host-Dienste, Capability-Negotiation und explizite Validierung auszurichten.

Bevor eine Änderung als abgeschlossen gilt, müssen Laufzeitverhalten, Ressourcen, Lokalisierung, Persistenz, Lifecycle, Eingabe, Audio und der jeweilige Desktop-/Mobile-Paketpfad geprüft werden.

## Umfang und Zweck

> **Deutsch · v0.7.0 core documentation**

LeoMiniGames ist ein modulares Qt-6-/Qt-Quick-System für Minispiele, Laufzeit und Inhalte. Dieses Sprachportal bündelt die v0.7.0-Dokumentation für Nutzer, Entwickler und technische Referenzen.

## Verwandte Kernseiten

- [Erste Schritte](DE-Getting-Started)
- [Benutzerhandbuch](DE-User-Guide)
- [Architektur](DE-Architecture)
- [Entwicklerhandbuch](DE-Developer-Guide)
- [Paket & SDK](DE-Package-SDK)
- [Themes & Lokalisierung](DE-Theme-Localization)
- [Speichern & Lebenszyklus](DE-Save-Lifecycle)
- [Vertrauen & Sicherheit](DE-Trust-Security)
- [Build & Fehlerbehebung](DE-Build-Troubleshooting)
- [FAQ](DE-FAQ)
- [v0.7.0](DE-Version-0.7.0)

## Übersetzungsstatus

Core-page coverage: **complete for the current v0.7.0 application locale set**. Deep API/ABI specifications remain canonical in English so exact contracts do not drift between translations. Native-speaker review is still welcome for wording improvements.

## Kanonische technische Referenzen

- [English canonical technical home](EN-Home)
- [Documentation map](Documentation-Map)

## Verwandte Kernseiten

- [Erste Schritte](DE-Getting-Started)
- [Benutzerhandbuch](DE-User-Guide)
- [Entwicklerhandbuch](DE-Developer-Guide)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Lokalisierte Vertragszusammenfassung

In v0.7.0 bleiben unterstützte v0.5/v0.6-RCC-Pakete gültig, auch wenn `api_version` fehlt; moderne Pakete handeln `api_version` und `required_capabilities` aus. Neue RCC-Pakete verwenden intern den Präfix `/` und werden unter `qrc:/mods/<id>/` eingehängt; das historische Layout `/mods/<id>` wird nur akzeptiert, wenn der Namespace vollständig eingeschlossen bleibt. Externes QML läuft in einer separaten `QQmlEngine` mit spielbezogenen Facades; das reduziert Privilegien, ist aber keine Prozess-Sandbox. Dauerhafter Spielstand gehört in `GameSave`, Einstellungen in `GameSettings`. Official/Verified/Native-L3-Vertrauen kann nicht aus `manifest.json` entstehen, sondern nur aus autoritativen YoungLion-Trust-Metadaten. Audio und Haptik sind optionale Fähigkeiten und müssen sicher ausfallen.

## Release- und QA-Erwartungen

Vor Veröffentlichung oder Release müssen QML-Parsing und Ressourcen, `save → disk → reload → restore`, Background/Foreground und sofortiges Schließen nach wichtigen Aktionen, Laufzeitwechsel von Sprache/Thema, Platzhalter-Parität, Desktop-Maus/Tastatur und mobile Touch/Safe-Area-Pfade, Audio/Haptik-Fallback, RCC-Namespace und Trust-Metadaten geprüft werden. CI, statische Validatoren, Simulatoren und Cross-Builds sind Nachweise, ersetzen aber keine Tests auf realer Hardware.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktischer Ablauf

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## Exakter v0.7.0-Vertrag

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




## Kompatibilität und Fehlerfälle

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

## Release-Checkliste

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

> API-Namen, Manifest-Schlüssel, Dateiformate und Trust-Semantik sind im Repository-Quellcode kanonisch. Bei Konflikten gilt der Quellvertrag.

## Verwandte Seiten

[Home](DE-Home) · [Getting Started](DE-Getting-Started) · [User Guide](DE-User-Guide) · [Architecture](DE-Architecture) · [Content System](DE-Content-System) · [Developer Guide](DE-Developer-Guide) · [Package & SDK](DE-Package-SDK) · [Host Services](DE-Host-Services) · [Plugin Levels](DE-Plugin-Levels) · [Theme & Localization](DE-Theme-Localization) · [Localization](DE-Localization) · [Save & Lifecycle](DE-Save-Lifecycle) · [Save System](DE-Save-System) · [Publisher Trust & Security](DE-Trust-Security) · [Security Model](DE-Security-Model) · [Build & Troubleshooting](DE-Build-Troubleshooting) · [Testing & QA](DE-Testing-QA) · [Licensing & Publishing](DE-Licensing-Publishing) · [FAQ](DE-FAQ) · [Version 0.7.0](DE-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
