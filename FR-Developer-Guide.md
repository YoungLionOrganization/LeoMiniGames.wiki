# Guide développeur — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Cette page documente en détail Developer Guide pour LeoMiniGames v0.7.0. Elle combine les étapes pratiques pour utilisateurs, développeurs, éditeurs et mainteneurs avec les règles exactes d’exécution et de paquet.

**Cette langue est prise en charge par l’application v0.7.0.**

La règle centrale de v0.7.0 est de préserver le contenu hérité pris en charge tout en orientant le nouveau contenu vers des services hôte limités, la négociation de capacités et une validation explicite.

Avant qu’une modification soit considérée comme terminée, il faut vérifier le comportement runtime, les ressources, la localisation, la persistance, le cycle de vie, les entrées, l’audio et l’empaquetage desktop/mobile.

## Portée et objectif

> **Français · v0.7.0 core documentation**

Les auteurs de jeux/mods doivent réutiliser les services host au lieu de créer des systèmes parallèles de sauvegarde, thème, i18n, audio ou lifecycle. Les paquets legacy restent valides et les paquets modernes peuvent déclarer leurs exigences.

## Points contractuels v0.7.0

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## Références techniques canoniques

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## Pages principales associées

- [Paquets et SDK](FR-Package-SDK)
- [Thèmes et localisation](FR-Theme-Localization)
- [Sauvegarde et cycle de vie](FR-Save-Lifecycle)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Résumé localisé du contrat

En v0.7.0, les paquets RCC v0.5/v0.6 pris en charge restent valides même sans `api_version`; les paquets modernes négocient `api_version` et `required_capabilities`. Les nouveaux RCC utilisent le préfixe interne `/` et sont montés sous `qrc:/mods/<id>/`; l’ancien layout `/mods/<id>` n’est accepté que si le namespace reste entièrement confiné. Le QML externe s’exécute dans un `QQmlEngine` séparé avec des façades limitées au jeu : cela réduit les privilèges sans constituer une sandbox de processus. L’état durable va dans `GameSave`, les préférences dans `GameSettings`. Le statut Official/Verified/Native-L3 ne peut pas être créé par `manifest.json` et doit provenir de métadonnées YoungLion autoritatives. Audio et haptique sont optionnels et doivent échouer sans bloquer le jeu.

## Attentes de publication et QA

Avant publication, vérifier le parsing QML et les ressources, la chaîne `save → disk → reload → restore`, background/foreground et fermeture immédiate après une action importante, les changements de langue/thème à chaud, la parité des placeholders, souris/clavier desktop et touch/safe-area mobile, le fallback audio/haptique, le namespace RCC et les métadonnées de confiance. CI, validateurs statiques, simulateurs et cross-builds sont des preuves, mais ne remplacent pas le QA sur appareil réel.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Flux de travail pratique

1. Start from ExampleModernMod.
2. Define manifest.json and a safe relative entry such as Main.qml.
3. Build resources into an RCC using canonical prefix /.
4. Run static validation and Developer Lab diagnostics.
5. Test desktop mouse/keyboard plus mobile touch/lifecycle paths.
6. Only then publish/update the catalog package.

## Contrat exact v0.7.0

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


## Compatibilité et cas d’échec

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

## Liste de contrôle de publication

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

> Les noms d’API, clés de manifeste, formats de fichier et règles de confiance sont canoniques dans le code source du dépôt. En cas de conflit, le contrat source prévaut.

## Pages associées

[Home](FR-Home) · [Getting Started](FR-Getting-Started) · [User Guide](FR-User-Guide) · [Architecture](FR-Architecture) · [Content System](FR-Content-System) · [Developer Guide](FR-Developer-Guide) · [Package & SDK](FR-Package-SDK) · [Host Services](FR-Host-Services) · [Plugin Levels](FR-Plugin-Levels) · [Theme & Localization](FR-Theme-Localization) · [Localization](FR-Localization) · [Save & Lifecycle](FR-Save-Lifecycle) · [Save System](FR-Save-System) · [Publisher Trust & Security](FR-Trust-Security) · [Security Model](FR-Security-Model) · [Build & Troubleshooting](FR-Build-Troubleshooting) · [Testing & QA](FR-Testing-QA) · [Licensing & Publishing](FR-Licensing-Publishing) · [FAQ](FR-FAQ) · [Version 0.7.0](FR-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Developer-Guide) · [🌐](Languages)
