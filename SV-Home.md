# Hem — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Den här sidan dokumenterar Home för LeoMiniGames v0.7.0 i detalj. Praktiska steg för användare, utvecklare, publicerare och underhållare kombineras med exakta runtime- och paketregler.

**Det här språket stöds av v0.7.0-applikationen.**

Huvudregeln i v0.7.0 är att bevara stödd legacy-innehåll samtidigt som nytt innehåll använder scoped host services, capability negotiation och tydlig validering.

Innan en ändring räknas som klar ska runtime-beteende, resurser, lokalisering, persistens, lifecycle, input, audio och relevant desktop/mobile-paketering verifieras.

## Omfattning och syfte

> **Svenska · v0.7.0 core documentation**

LeoMiniGames är en modulär Qt 6 / Qt Quick-baserad minispelslauncher, runtime och innehållsekosystem. Den här språkportalen samlar v0.7.0-dokumentation för användare, utvecklare och teknisk referens.

## Relaterade kärnsidor

- [Kom igång](SV-Getting-Started)
- [Användarguide](SV-User-Guide)
- [Arkitektur](SV-Architecture)
- [Utvecklarguide](SV-Developer-Guide)
- [Paket och SDK](SV-Package-SDK)
- [Teman och lokalisering](SV-Theme-Localization)
- [Sparning och livscykel](SV-Save-Lifecycle)
- [Förtroende och säkerhet](SV-Trust-Security)
- [Build och felsökning](SV-Build-Troubleshooting)
- [FAQ](SV-FAQ)
- [v0.7.0](SV-Version-0.7.0)

## Översättningsstatus

Core-page coverage: **complete for the current v0.7.0 application locale set**. Deep API/ABI specifications remain canonical in English so exact contracts do not drift between translations. Native-speaker review is still welcome for wording improvements.

## Kanoniska tekniska referenser

- [English canonical technical home](EN-Home)
- [Documentation map](Documentation-Map)

## Relaterade kärnsidor

- [Kom igång](SV-Getting-Started)
- [Användarguide](SV-User-Guide)
- [Utvecklarguide](SV-Developer-Guide)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Lokaliserad kontraktssammanfattning

I v0.7.0 förblir stödda v0.5/v0.6-RCC-paket giltiga även utan `api_version`; moderna paket förhandlar `api_version` och `required_capabilities`. Nya RCC-paket använder intern prefix `/` och monteras under `qrc:/mods/<id>/`; den historiska layouten `/mods/<id>` accepteras bara när namespace är helt inneslutet. Extern QML körs i en separat `QQmlEngine` med spelspecifika facades; detta minskar privilegier men är inte en process-sandbox. Beständigt spelläge hör hemma i `GameSave`, preferenser i `GameSettings`, och Official/Verified/Native-L3-förtroende kommer från auktoritativa YoungLion-metadata, inte från `manifest.json`. Audio och haptics är valfria capabilities och ska kunna fallera säkert.

## Release- och QA-förväntningar

Före publicering ska QML-parsning och resurser, `save → disk → reload → restore`, background/foreground och omedelbar stängning efter viktiga åtgärder, språk-/temabyte i runtime, placeholder-paritet, desktop-mus/tangentbord och mobil touch/safe-area, audio/haptics-fallback, RCC-namespace och trust metadata verifieras. CI, statiska validatorer, simulatorer och cross-builds är bevis men ersätter inte QA på riktig hårdvara.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktiskt arbetsflöde

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## Exakt v0.7.0-kontrakt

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




## Kompatibilitet och fel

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

## Releasechecklista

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

> API-namn, manifestnycklar, filformat och trust-semantik är kanoniska i repository-källan. Vid konflikt gäller källkontraktet.

## Relaterade sidor

[Home](SV-Home) · [Getting Started](SV-Getting-Started) · [User Guide](SV-User-Guide) · [Architecture](SV-Architecture) · [Content System](SV-Content-System) · [Developer Guide](SV-Developer-Guide) · [Package & SDK](SV-Package-SDK) · [Host Services](SV-Host-Services) · [Plugin Levels](SV-Plugin-Levels) · [Theme & Localization](SV-Theme-Localization) · [Localization](SV-Localization) · [Save & Lifecycle](SV-Save-Lifecycle) · [Save System](SV-Save-System) · [Publisher Trust & Security](SV-Trust-Security) · [Security Model](SV-Security-Model) · [Build & Troubleshooting](SV-Build-Troubleshooting) · [Testing & QA](SV-Testing-QA) · [Licensing & Publishing](SV-Licensing-Publishing) · [FAQ](SV-FAQ) · [Version 0.7.0](SV-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
