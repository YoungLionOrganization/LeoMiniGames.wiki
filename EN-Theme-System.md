<!-- LMG-WIKI: v0.7.0 | locale=EN | page=Theme-System -->
> **LeoMiniGames Wiki · v0.7.0** · [EN Home](EN-Home) · [Languages](Languages) · [v0.7.0](EN-Version-0.7.0)

# Theme system

LeoMiniGames uses one host-owned runtime design-token contract. Games should consume semantic aliases instead of inventing a second theme system.

## What themes can control

- color palettes and state colors;
- spacing, margins, padding and gaps;
- radii, borders and focus rings;
- typography;
- opacity, scale, motion duration and easing;
- elevation/shadow values;
- touch targets and control geometry;
- page/card/dialog/market/game presentation metrics;
- solid, gradient and texture-backed surfaces.

The built-in theme contains a large primitive-token set and thousands of semantic aliases. **Aliases are the stable contract; raw primitives are implementation details.**

## Runtime

`ThemeManager` is exposed as `ThemeRuntime` / `GameTheme`. Changing the active theme updates runtime revision so compliant QML bindings can refresh without restart. Exactly one theme is active at a time; the built-in theme remains a fallback.

## External theme package

```text
/theme/theme.json
/theme/assets/...
```

External themes are data-only. Supported resource types are limited to theme data/assets; QML, JavaScript, native libraries and executables do not belong in a theme package.

## Protected gameplay boundary

Themes must not own board sizes, scoring rules, RNG, difficulty definitions, economy values or other gameplay mechanics.

## Developer usage

```qml
property color warningColor: GameTheme.color("color.danger")
property real hudGap: GameTheme.number("alias.gameHud.gap")
property var tileSurface: GameTheme.surface("surface.gameTile")
```

If a token/surface is missing, the built-in theme supplies fallback values.
