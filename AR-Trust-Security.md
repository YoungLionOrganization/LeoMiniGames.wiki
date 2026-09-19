# الثقة والأمان — LeoMiniGames v0.7.0

> **العربية · v0.7.0 core documentation**

يُعامل محتوى RCC الخارجي على أنه غير موثوق حتى التحقق. يفحص host namespace وcapabilities وpublisher trust، ويبقى Native/L3 مساراً منفصلاً عالي الثقة.

## مرتكزات عقد v0.7.0

- **External content:** untrusted until validated
- **Publisher trust:** authoritative only from trusted YoungLion catalog boundary
- **Manifest:** official/verified/native/plugin_level claims are not authority
- **Developer RCC:** session-only; cannot escalate to Native/L3
- **Native/L3:** review/hash/trust gated; dynamic loading disabled on Android/iOS
- **Network:** modern external packages require declared HTTPS/network capability

## المراجع التقنية المعتمدة

- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`docs/PLUGIN_LEVELS.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_LEVELS.md)

## الصفحات الأساسية المرتبطة

- [المعمارية](AR-Architecture)
- [الحزم و SDK](AR-Package-SDK)
- [البناء واستكشاف الأخطاء](AR-Build-Troubleshooting)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
