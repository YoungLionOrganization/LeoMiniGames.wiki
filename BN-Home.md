# বাংলা — LeoMiniGames Wiki

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->
<!-- runtime-support: planned-not-v0.7.0 -->

এই পৃষ্ঠায় LeoMiniGames v0.7.0-এর Home বিস্তারিতভাবে নথিভুক্ত করা হয়েছে এবং ব্যবহারিক ধাপের সঙ্গে সঠিক runtime ও package নিয়ম একত্র করা হয়েছে।

**এই ভাষায় নথি সম্পূর্ণ, তবে অ্যাপ্লিকেশনের ভাষা সমর্থন পরিকল্পিত এবং v0.7.0-এ সমর্থিত বলে দাবি করা হয় না।**

মূল নীতি হলো সমর্থিত legacy বিষয়বস্তু অক্ষুণ্ণ রাখা এবং নতুন বিষয়বস্তুতে scoped host services, capability negotiation ও স্পষ্ট validation ব্যবহার করা।

পরিবর্তন সম্পূর্ণ ধরার আগে runtime আচরণ, resources, localization, persistence, lifecycle, input, audio এবং সংশ্লিষ্ট desktop/mobile packaging পথ যাচাই করুন।

## পরিধি ও উদ্দেশ্য

> **Planned documentation locale · v0.7.0**

এই ভাষাটি ভবিষ্যৎ ডকুমেন্টেশন সম্প্রসারণের জন্য প্রস্তুত করা হয়েছে। LeoMiniGames v0.7.0 এখনো এটিকে বর্তমান app locale হিসেবে ঘোষণা করে না।

This page reserves a stable wiki namespace for future translation work. It does **not** claim v0.7.0 application/runtime support.

- [English documentation](EN-Home)
- [Languages and coverage](Languages)
- [Language expansion policy](Language-Expansion-Policy)


<!-- LMG-WIKI-LOCALIZED-CONTRACT-V4 -->
## স্থানীয়কৃত চুক্তির সারাংশ

v0.7.0-এ সমর্থিত v0.5/v0.6 RCC প্যাকেজে `api_version` না থাকলেও সেগুলো বৈধ থাকে; আধুনিক প্যাকেজ `api_version` ও `required_capabilities` নিয়ে negotiation করে। নতুন RCC অভ্যন্তরীণ prefix `/` ব্যবহার করে এবং host এগুলোকে `qrc:/mods/<id>/`-এর নিচে mount করে; পুরোনো `/mods/<id>` layout কেবল namespace সম্পূর্ণভাবে প্যাকেজের মধ্যে সীমাবদ্ধ থাকলে গ্রহণ করা হয়। External QML আলাদা `QQmlEngine`-এ game-scoped facade দিয়ে চলে; এতে privilege কমে, তবে এটি process sandbox নয়। স্থায়ী game state `GameSave`, preferences `GameSettings`-এ থাকে; Official/Verified/Native-L3 trust `manifest.json` থেকে আসে না, authoritative YoungLion metadata থেকে আসে। Audio ও haptics optional capability এবং failure হলে নিরাপদভাবে degrade করতে হবে।

## Release ও QA প্রত্যাশা

প্রকাশের আগে QML/resources, `save → disk → reload → restore`, background/foreground এবং গুরুত্বপূর্ণ action-এর পর সঙ্গে সঙ্গে close, runtime language/theme switching, placeholder parity, desktop mouse/keyboard ও mobile touch/safe-area, audio/haptics fallback, RCC namespace এবং trust metadata যাচাই করুন। CI, static validator, simulator ও cross-build প্রমাণ দেয়, কিন্তু real-device QA-এর বিকল্প নয়।

<!-- translation-status: complete-draft; native-review: recommended; identifiers: canonical -->

<details>
<summary>EN · API / ABI / manifest</summary>

<!-- LMG-WIKI-EXPANDED-V3 -->

## ব্যবহারিক কাজের ধারা

1. Choose the language Home page.
2. Follow User Guide for application use or Developer Guide for content development.
3. Use Host Services / Package SDK for implementation details.
4. Use Security Model and Build & Troubleshooting before release.
5. Use Version 0.7.0 to verify which statements belong to this release.

## সুনির্দিষ্ট v0.7.0 চুক্তি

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




## সামঞ্জস্য ও ব্যর্থতার অবস্থা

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

## রিলিজ যাচাই তালিকা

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

> API নাম, manifest keys, file formats ও trust semantics-এর canonical উৎস repository source। দ্বন্দ্ব হলে source contract প্রাধান্য পাবে।

## সম্পর্কিত পৃষ্ঠা

[Home](BN-Home) · [Getting Started](BN-Getting-Started) · [User Guide](BN-User-Guide) · [Architecture](BN-Architecture) · [Content System](BN-Content-System) · [Developer Guide](BN-Developer-Guide) · [Package & SDK](BN-Package-SDK) · [Host Services](BN-Host-Services) · [Plugin Levels](BN-Plugin-Levels) · [Theme & Localization](BN-Theme-Localization) · [Localization](BN-Localization) · [Save & Lifecycle](BN-Save-Lifecycle) · [Save System](BN-Save-System) · [Publisher Trust & Security](BN-Trust-Security) · [Security Model](BN-Security-Model) · [Build & Troubleshooting](BN-Build-Troubleshooting) · [Testing & QA](BN-Testing-QA) · [Licensing & Publishing](BN-Licensing-Publishing) · [FAQ](BN-FAQ) · [Version 0.7.0](BN-Version-0.7.0)

</details>

---

[`source`](https://github.com/YoungLionOrganization/LeoMiniGames/commit/f340c22db5bab6b6a3a99d58b891294adec5d15a) · [EN](EN-Home) · [🌐](Languages)
