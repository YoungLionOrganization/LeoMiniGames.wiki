# Contributing — LeoMiniGames v0.7.0

<!-- LMG-WIKI-MANAGED: v5 | SOURCE-SNAPSHOT: f340c22db5bab6b6a3a99d58b891294adec5d15a -->

Contributions should preserve LeoMiniGames' modularity, backward compatibility and platform boundaries rather than only making a local build pass.

## Before changing code

Identify the affected contract: host shell, built-in plugin, external RCC API, theme package, save/settings format, publisher trust, build/packaging or backend integration. Prefer the existing host service over introducing a second save/theme/i18n/audio/input subsystem.

## Compatibility

Do not break a supported v0.5/v0.6 package solely to make v0.7 internals cleaner. Use adapters, migration and fallback where safe. Security compatibility is scoped: do not restore raw host-global privilege to external QML.

## Validation expectations

Run the repository static validators and the relevant Qt build/CTest lanes. For package/runtime changes, add or update compatibility fixtures. For mobile/UI changes, static/CI evidence is not equivalent to physical-device QA; record what was and was not actually exercised.

## Documentation

When a public API/manifest/build/security contract changes, update the source documentation and Wiki together. Exact identifiers must match source. Version-scoped Wiki pages should not silently rewrite historical behavior.

## Licensing

The current host/core is source-available under `LicenseRef-LMG-SAPEL-1.0`. Contributions must follow current contributor terms/CLA requirements. Publisher packages and explicitly marked SDK/template material can have separate licensing; third-party material keeps its own license. Do not revive obsolete GPL/F-Droid-main statements for current source-available editions.

## Pull-request quality gate

- focused change with rationale;
- build/runtime path identified;
- regression/compatibility implications stated;
- save/i18n/theme/input/audio/lifecycle reviewed when relevant;
- resource/package/version files updated consistently;
- tests/validators added where practical;
- real-device testing claimed only when performed;
- legal/third-party notices preserved.

Canonical sources: [`CONTRIBUTING.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/f340c22db5bab6b6a3a99d58b891294adec5d15a/CONTRIBUTING.md), [`CONTRIBUTOR_LICENSE_AGREEMENT.md`](https://github.com/YoungLionOrganization/LeoMiniGames/blob/f340c22db5bab6b6a3a99d58b891294adec5d15a/CONTRIBUTOR_LICENSE_AGREEMENT.md) and [Licensing & Publishing](EN-Licensing-Publishing).
