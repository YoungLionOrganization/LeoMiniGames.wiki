# आर्किटेक्चर — LeoMiniGames v0.7.0

> **हिन्दी · v0.7.0 core documentation**

v0.7.0 architecture shell, Game Host, external QML runtime और game-scoped host services को अलग करता है। backward compatibility unrestricted host access लौटाकर नहीं, बल्कि adapters और package negotiation से रखी जाती है।

## v0.7.0 अनुबंध आधार

- **Shell:** owns UI, package installation, trusted metadata and global settings
- **Runtime:** Game Host / external game runtime
- **External QML:** separate QQmlEngine + game-scoped facades
- **Package mount:** qrc:/mods/<id>/
- **Compatibility:** v0.5/v0.6 adapters + v0.7 API/capability negotiation

## कैनोनिकल तकनीकी संदर्भ

- [`README.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/README.md)
- [`SECURITY.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/SECURITY.md)
- [`COMPATIBILITY_REPORT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/main/COMPATIBILITY_REPORT.md)

## संबंधित मुख्य पेज

- [डेवलपर गाइड](HI-Developer-Guide)
- [पैकेज और SDK](HI-Package-SDK)
- [विश्वास और सुरक्षा](HI-Trust-Security)

> Exact API names, manifest keys, file formats and trust semantics are defined by the English canonical references and repository source. This localized core page is maintained for v0.7.0 navigation and explanation.
