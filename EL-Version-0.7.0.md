# v0.7.0 — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: v0.7.0 -->

Αυτή η σελίδα τεκμηριώνει αναλυτικά το Version 0.7.0 για το LeoMiniGames v0.7.0. Συνδυάζει πρακτικά βήματα για χρήστες, προγραμματιστές, publishers και maintainers με τους ακριβείς κανόνες runtime και πακέτων.

**Αυτή η γλώσσα υποστηρίζεται από την εφαρμογή v0.7.0.**

Ο βασικός κανόνας της v0.7.0 είναι η διατήρηση του υποστηριζόμενου legacy περιεχομένου και η χρήση scoped host services, capability negotiation και ρητής επικύρωσης για νέο περιεχόμενο.

Πριν θεωρηθεί ολοκληρωμένη μια αλλαγή, πρέπει να ελεγχθούν runtime συμπεριφορά, πόροι, localization, persistence, lifecycle, input, audio και η σχετική διαδρομή packaging desktop/mobile.

## Εύρος και σκοπός

> **Ελληνικά · v0.7.0 core documentation**

Το v0.7.0 είναι compatibility-first security/SDK release: διατηρεί υποστηριζόμενο v0.5/v0.6 RCC content και προσθέτει scoped services, ισχυρότερα trust boundaries, καλύτερο persistence και modern negotiation.

## Σταθερά σημεία v0.7.0

- **Release focus:** compatibility-first security and SDK upgrade
- **Legacy packages:** preserved through scoped adapters and contained legacy mount support
- **Modern packages:** explicit API/capability negotiation
- **Persistence:** forced lifecycle saves + atomic checked save format
- **Security:** scoped external QML services + authoritative publisher trust
- **Developer tooling:** Developer Lab + diagnostics + session RCC validation

## Κανονικές τεχνικές αναφορές

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)

## Σχετικές βασικές σελίδες

- [Αρχιτεκτονική](EL-Architecture)
- [Εμπιστοσύνη και ασφάλεια](EL-Trust-Security)
- [Build και αντιμετώπιση προβλημάτων](EL-Build-Troubleshooting)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## Τοπικοποιημένη σύνοψη συμβολαίου

Στην v0.7.0, τα υποστηριζόμενα πακέτα RCC v0.5/v0.6 παραμένουν έγκυρα χωρίς `api_version`, ενώ τα σύγχρονα πακέτα διαπραγματεύονται `api_version` και `required_capabilities`. Τα νέα RCC χρησιμοποιούν εσωτερικό prefix `/` και γίνονται mount κάτω από `qrc:/mods/<id>/`· το ιστορικό `/mods/<id>` γίνεται δεκτό μόνο όταν το namespace παραμένει πλήρως περιορισμένο. Το εξωτερικό QML εκτελείται σε ξεχωριστό `QQmlEngine` με game-scoped facades· αυτό μειώνει τα προνόμια αλλά δεν είναι process sandbox. Η μόνιμη κατάσταση ανήκει στο `GameSave`, οι προτιμήσεις στο `GameSettings`, και η εμπιστοσύνη Official/Verified/Native-L3 προέρχεται από έγκυρα YoungLion metadata, όχι από το `manifest.json`. Audio και haptics είναι προαιρετικά capabilities και πρέπει να αποτυγχάνουν με ασφάλεια.

## Απαιτήσεις release και QA

Πριν από δημοσίευση ελέγξτε QML/resources, `save → disk → reload → restore`, background/foreground και άμεσο κλείσιμο μετά από σημαντική ενέργεια, αλλαγή γλώσσας/θέματος σε runtime, parity placeholders, desktop mouse/keyboard και mobile touch/safe-area, fallback audio/haptics, RCC namespace και trust metadata. CI, static validators, simulators και cross-builds είναι τεκμήρια, αλλά δεν αντικαθιστούν QA σε πραγματική συσκευή.

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## Πρακτική ροή εργασίας

1. Check the application/package version first.
2. Use v0.7.0 behavior when diagnosing v0.7.0 installs.
3. Document later behavior under a new version section/page.
4. Use migration notes when a later release changes an existing contract.

## Ακριβής σύμβαση v0.7.0

Version-specific compatibility, security, SDK, build and documentation scope for LeoMiniGames v0.7.0.

- v0.7.0 is a compatibility-first security and SDK upgrade.
- Supported v0.5/v0.6 RCC packages remain valid through negotiation/adapters.
- New packages use explicit API/capability metadata and canonical RCC prefix /.
- Publisher trust is authoritative only from trusted YoungLion boundaries.
- Lifecycle force-save, scoped services, input portability and capability-aware audio are part of the v0.7.0 hardening work.
- Documentation statements on this page must not be silently changed to describe a future incompatible release.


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




## Συμβατότητα και περιπτώσεις αποτυχίας

- Do not backport future guarantees into the v0.7.0 historical contract.
- Do not remove compatibility notes merely because new packages no longer need them.
- Do not call configured CI lanes physically verified without device evidence.

### Practical release gates

- The package/application must parse and load without QML syntax, missing-resource or invalid-property errors.
- A state-changing action must survive `save -> disk -> reload -> restore` when that state is documented as persistent.
- Runtime language changes must not leave stale fallback text, placeholder mismatches or clipped critical controls.
- Theme changes must not modify gameplay rules or require private application QML imports.
- Audio/haptics failures must degrade gracefully; they must not crash the game or block gameplay.
- Background/foreground and immediate close after an important transaction must not lose committed progress.
- Desktop input and mobile touch/swipe/drag paths must remain usable; safe areas and high-DPI layouts must be checked.
- Old supported RCC packages must remain loadable through compatibility adapters unless they relied on unsupported/private host internals.

## Λίστα ελέγχου έκδοσης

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

- [`RELEASES.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/RELEASES.md)
- [`CHANGELOG.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/CHANGELOG.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

> Τα ονόματα API, τα manifest keys, τα file formats και η trust semantics ορίζονται κανονικά στον source του repository. Σε σύγκρουση υπερισχύει το source contract.

## Σχετικές σελίδες

[Home](EL-Home) · [Getting Started](EL-Getting-Started) · [User Guide](EL-User-Guide) · [Architecture](EL-Architecture) · [Content System](EL-Content-System) · [Developer Guide](EL-Developer-Guide) · [Package & SDK](EL-Package-SDK) · [Host Services](EL-Host-Services) · [Plugin Levels](EL-Plugin-Levels) · [Theme & Localization](EL-Theme-Localization) · [Localization](EL-Localization) · [Save & Lifecycle](EL-Save-Lifecycle) · [Save System](EL-Save-System) · [Publisher Trust & Security](EL-Trust-Security) · [Security Model](EL-Security-Model) · [Build & Troubleshooting](EL-Build-Troubleshooting) · [Testing & QA](EL-Testing-QA) · [Licensing & Publishing](EL-Licensing-Publishing) · [FAQ](EL-FAQ) · [Version 0.7.0](EL-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Version-0.7.0) · [🌐](Languages)
