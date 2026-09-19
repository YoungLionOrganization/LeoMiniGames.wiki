<!-- LMG-WIKI: v0.7.0 | locale=EN | page=RCC-Package-Format -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# RCC package format

## Canonical v0.7 authoring layout

```text
RCC internal prefix: /
manifest.json
Main.qml
assets/
i18n/
```

For package ID `example_game`, the host mounts resources as:

```text
qrc:/mods/example_game/manifest.json
qrc:/mods/example_game/Main.qml
qrc:/mods/example_game/assets/...
qrc:/mods/example_game/i18n/...
```

Do **not** bake `/mods/<id>` into newly authored packages. That internal prefix is a legacy compatibility path.

## Legacy RCC prefix

Historical packages may already contain `/mods/<id>`. v0.7 can support them only when every resource is contained under that same package namespace. A package that attempts to inject resources into host namespaces such as `/themes` or `/i18n` is rejected.

## Manifest model

Modern packages may declare API version, required capabilities, entry point and other metadata. New metadata is additive; missing `api_version` can signal a legacy package.

A manifest request for higher privilege is only a request. It cannot grant Verified, Official or Native/L3 authority.

## Build

Typical Qt command:

```text
rcc -binary mod.qrc -o <id>-<version>.rcc
```

The final package should be validated before publishing. Prefer Developer Lab for local inspection/mount testing.

## Resource hygiene

- use deterministic relative paths;
- avoid duplicate aliases;
- ensure the declared entry exists;
- keep all assets inside the package namespace;
- include only resources actually needed;
- do not hide executable/native payloads in data-only content types.
