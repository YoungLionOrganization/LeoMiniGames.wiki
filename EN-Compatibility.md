<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Compatibility -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Backward compatibility and migration

v0.7.0 intentionally supports three package paths.

## 1. v0.5/v0.6 legacy package

Missing `api_version` is accepted. Legacy context names are supplied by compatibility facades when the package relies on supported public behavior.

## 2. Legacy RCC prefix

An RCC that already embeds `/mods/<id>` may be accepted if every resource remains inside that namespace. This path exists for compatibility, not for new authoring.

## 3. v0.7 modern package

Explicit API/capability negotiation is used. Modern packages should declare only capabilities they genuinely require and should handle optional capabilities gracefully.

## What compatibility does not restore

Compatibility does not grant old packages private or dangerous host internals such as unrestricted filesystem access, package installation/removal, arbitrary native loading or global security mutation.

If an old package depended on private implementation details rather than the public contract, v0.7 should emit a readable incompatibility diagnostic instead of silently granting privilege.

## Migration strategy

1. make the legacy package run unchanged first;
2. document compatibility warnings;
3. migrate to modern service names/capabilities incrementally;
4. retest save, i18n, theme, audio, input and lifecycle;
5. only remove the compatibility path after an explicit deprecation policy and release window.
