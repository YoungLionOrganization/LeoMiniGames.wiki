# Tin cậy và bảo mật — LeoMiniGames v0.7.0

> **Tiếng Việt · v0.7.0 core documentation**

Nội dung RCC bên ngoài được xem là không đáng tin cho đến khi xác thực. Host kiểm tra namespace, capabilities và publisher trust; Native/L3 là đường riêng có mức tin cậy cao hơn.

## Mốc hợp đồng v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## Tham chiếu kỹ thuật chuẩn

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## Trang cốt lõi liên quan

- [Kiến trúc](VI-Architecture)
- [Gói và SDK](VI-Package-SDK)
- [Build và khắc phục sự cố](VI-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
