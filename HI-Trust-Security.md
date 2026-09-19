# विश्वास और सुरक्षा — LeoMiniGames v0.7.0

> **हिन्दी · v0.7.0 core documentation**

External RCC content validation तक untrusted माना जाता है। Host namespace, capabilities और publisher trust जाँचता है; Native/L3 अलग high-trust path रहता है।

## v0.7.0 अनुबंध आधार

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## कैनोनिकल तकनीकी संदर्भ

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## संबंधित मुख्य पेज

- [आर्किटेक्चर](HI-Architecture)
- [पैकेज और SDK](HI-Package-SDK)
- [बिल्ड और समस्या समाधान](HI-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
