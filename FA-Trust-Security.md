# اعتماد و امنیت — LeoMiniGames v0.7.0

> **فارسی · v0.7.0 core documentation**

محتوای RCC خارجی تا زمان validation غیرقابل اعتماد در نظر گرفته می‌شود. Host، namespace و capabilities و publisher trust را بررسی می‌کند و Native/L3 مسیر جداگانه‌ای با اعتماد بالاتر است.

## نقاط ثابت قرارداد v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## مرجع فنی کانونی

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## صفحه‌های اصلی مرتبط

- [معماری](FA-Architecture)
- [بسته و SDK](FA-Package-SDK)
- [ساخت و رفع اشکال](FA-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
