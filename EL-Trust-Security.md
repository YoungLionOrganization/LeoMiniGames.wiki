# Εμπιστοσύνη και ασφάλεια — LeoMiniGames v0.7.0

> **Ελληνικά · v0.7.0 core documentation**

Το εξωτερικό RCC content θεωρείται μη έμπιστο μέχρι validation. Ο host ελέγχει namespace, capabilities και publisher trust, ενώ Native/L3 παραμένει ξεχωριστό high-trust μονοπάτι.

## Σταθερά σημεία v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Κανονικές τεχνικές αναφορές

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Σχετικές βασικές σελίδες

- [Αρχιτεκτονική](EL-Architecture)
- [Πακέτα και SDK](EL-Package-SDK)
- [Build και αντιμετώπιση προβλημάτων](EL-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
