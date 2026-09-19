# डेवलपर गाइड — LeoMiniGames v0.7.0

> **हिन्दी · v0.7.0 core documentation**

Game/mod authors को अलग save, theme, i18n, audio या lifecycle system बनाने के बजाय host services उपयोग करने चाहिए। Legacy packages मान्य रहते हैं; modern packages API/capability requirements घोषित कर सकते हैं।

## v0.7.0 अनुबंध आधार

- **Legacy starter:** mod-sdk/ExampleHelloMod
- **Modern starter:** mod-sdk/ExampleModernMod
- **Private module:** do not import private LeoMiniGames QML module
- **State:** `GameSave`
- **Preferences:** `GameSettings`
- **Statistics:** GameStats / Achievements
- **Localization:** `GameI18n`
- **Presentation:** GameTheme + semantic aliases

## कैनोनिकल तकनीकी संदर्भ

- [`docs/DEVELOPER_GUIDE.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/DEVELOPER_GUIDE.md)
- [`docs/PLUGIN_API.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/docs/PLUGIN_API.md)

## संबंधित मुख्य पेज

- [पैकेज और SDK](HI-Package-SDK)
- [थीम और स्थानीयकरण](HI-Theme-Localization)
- [सेव और लाइफसाइकल](HI-Save-Lifecycle)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
