# Security Model — Filipino — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

Detalyadong dinodokumento ng pahinang ito ang Security Model para sa LeoMiniGames v0.7.0 at pinagsasama ang praktikal na hakbang sa eksaktong runtime at package rules.

**Kumpleto ang dokumentasyon sa wikang ito, ngunit nakaplano pa ang language support ng application at hindi ito ipinapakitang suportado sa v0.7.0.**

Ang pangunahing prinsipyo ay panatilihin ang suportadong legacy content at gamitin sa bagong content ang scoped host services, capability negotiation, at malinaw na validation.

Bago ituring na kumpleto ang pagbabago, i-validate ang runtime behavior, resources, localization, persistence, lifecycle, input, audio, at kaugnay na desktop/mobile packaging path.

<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Naka-localize na buod ng kontrata

Sa v0.7.0, nananatiling valid ang suportadong v0.5/v0.6 RCC packages kahit walang `api_version`; ang modern packages ay nakikipag-negotiate gamit ang `api_version` at `required_capabilities`. Gumagamit ang bagong RCC ng internal prefix `/` at mina-mount ito ng host sa `qrc:/mods/<id>/`; ang makasaysayang `/mods/<id>` layout ay tinatanggap lamang kapag ganap na nakapaloob ang namespace sa package. Ang external QML ay tumatakbo sa hiwalay na `QQmlEngine` na may game-scoped facades; binabawasan nito ang privilege ngunit hindi ito process sandbox. Ang durable game state ay para sa `GameSave`, preferences sa `GameSettings`, at ang Official/Verified/Native-L3 trust ay galing sa authoritative YoungLion metadata, hindi sa `manifest.json`. Optional capabilities ang audio at haptics at dapat ligtas ang failure behavior.

## Mga inaasahan sa release at QA

Bago mag-publish, i-verify ang QML/resources, `save → disk → reload → restore`, background/foreground at agarang pagsara matapos ang mahalagang aksyon, runtime language/theme switching, placeholder parity, desktop mouse/keyboard at mobile touch/safe-area, audio/haptics fallback, RCC namespace at trust metadata. Evidence ang CI, static validators, simulators at cross-builds, ngunit hindi kapalit ng QA sa totoong device.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Praktikal na daloy ng trabaho

1. Identify the trust boundary being crossed.
2. Validate untrusted metadata before using it for paths, URLs or authority.
3. Keep host-global mutation behind scoped facades.
4. Fail closed for malformed identity, namespace or save metadata.
5. Redact secrets from diagnostics/security reports.

## Eksaktong kontrata ng v0.7.0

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




## Compatibility at mga failure case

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

## Release checklist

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

> Canonical sa repository source ang API names, manifest keys, file formats, at trust semantics. Kapag may conflict, source contract ang masusunod.

## Mga kaugnay na pahina

[Home](FIL-Home) · [Getting Started](FIL-Getting-Started) · [User Guide](FIL-User-Guide) · [Architecture](FIL-Architecture) · [Content System](FIL-Content-System) · [Developer Guide](FIL-Developer-Guide) · [Package & SDK](FIL-Package-SDK) · [Host Services](FIL-Host-Services) · [Plugin Levels](FIL-Plugin-Levels) · [Theme & Localization](FIL-Theme-Localization) · [Localization](FIL-Localization) · [Save & Lifecycle](FIL-Save-Lifecycle) · [Save System](FIL-Save-System) · [Publisher Trust & Security](FIL-Trust-Security) · [Security Model](FIL-Security-Model) · [Build & Troubleshooting](FIL-Build-Troubleshooting) · [Testing & QA](FIL-Testing-QA) · [Licensing & Publishing](FIL-Licensing-Publishing) · [FAQ](FIL-FAQ) · [Version 0.7.0](FIL-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Security-Model) · [🌐](Languages)
