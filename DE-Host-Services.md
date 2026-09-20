# Host Services — Deutsch — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Diese Seite dokumentiert Host Services für LeoMiniGames v0.7.0 ausführlich. Sie verbindet praktische Schritte für Benutzer, Entwickler, Publisher und Maintainer mit den verbindlichen Laufzeit- und Paketregeln.

**Diese Sprache wird von der v0.7.0-Anwendung unterstützt.**

Die zentrale Regel in v0.7.0 ist, unterstützte Legacy-Inhalte nicht zu brechen und neue Inhalte auf gescopte Host-Dienste, Capability-Negotiation und explizite Validierung auszurichten.

Bevor eine Änderung als abgeschlossen gilt, müssen Laufzeitverhalten, Ressourcen, Lokalisierung, Persistenz, Lifecycle, Eingabe, Audio und der jeweilige Desktop-/Mobile-Paketpfad geprüft werden.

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

1. Acquire services from the game context; do not discover host internals dynamically.
2. Probe capability or handle no-op behavior for optional features.
3. Keep persistent state in the correct service domain.
4. React to lifecycle events and force durable save at background/close boundaries.
5. Use semantic input/actions rather than per-layout key assumptions.

## Exakter v0.7.0-Vertrag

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


## Kompatibilität und Fehlerfälle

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

- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)
- [`docs/SAVE_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SAVE_SYSTEM.md)
- [`docs/SETTINGS_SYSTEM.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/SETTINGS_SYSTEM.md)

> API-Namen, Manifest-Schlüssel, Dateiformate und Trust-Semantik sind im Repository-Quellcode kanonisch. Bei Konflikten gilt der Quellvertrag.

## Verwandte Seiten

[Home](DE-Home) · [Getting Started](DE-Getting-Started) · [User Guide](DE-User-Guide) · [Architecture](DE-Architecture) · [Content System](DE-Content-System) · [Developer Guide](DE-Developer-Guide) · [Package & SDK](DE-Package-SDK) · [Host Services](DE-Host-Services) · [Plugin Levels](DE-Plugin-Levels) · [Theme & Localization](DE-Theme-Localization) · [Localization](DE-Localization) · [Save & Lifecycle](DE-Save-Lifecycle) · [Save System](DE-Save-System) · [Publisher Trust & Security](DE-Trust-Security) · [Security Model](DE-Security-Model) · [Build & Troubleshooting](DE-Build-Troubleshooting) · [Testing & QA](DE-Testing-QA) · [Licensing & Publishing](DE-Licensing-Publishing) · [FAQ](DE-FAQ) · [Version 0.7.0](DE-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Host-Services) · [🌐](Languages)
