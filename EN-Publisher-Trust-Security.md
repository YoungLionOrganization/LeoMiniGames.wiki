<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Publisher-Trust-Security -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Publisher trust and security

## Trust is not self-declared

Publisher status is resolved from authoritative catalog/backend/local trust metadata. A package manifest cannot make itself YoungLion Official, Verified or Native/L3.

Typical UI trust states include:

- YoungLion Official;
- Verified Native/L3;
- Verified;
- Unverified.

Legacy canonical catalog rows may be compatibility-mapped only inside the authoritative YoungLion catalog boundary. A third-party catalog cannot gain official trust by copying old fields.

## RCC security boundaries

Before mount, the runtime validates package identity, entry point, resource namespace, size/hash expectations and compatibility mode. Legacy internal `/mods/<id>` prefixes are accepted only when namespace-contained.

## External QML

External packages execute in a separate QML engine and receive scoped facades. Compatibility must not expose unrestricted:

- package manager operations;
- arbitrary host filesystem paths;
- application-global security settings;
- native plugin loading;
- cross-game settings/save namespaces.

## Native/L3

Native/L3 content is separately reviewed/authorized. It remains constrained by ABI, platform policy, dependency review and host security rules. Mobile platforms may disable native plugin loading.

## Developer packages

Local Developer Lab mounts are session-only and do not automatically gain publisher or native authority.

## Reporting

Security findings should include exact version, platform, package identity and reproduction details without publishing private credentials or signing material.
