<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Theme-System -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Tema sistemi

LeoMiniGames tek bir host-owned design-token sözleşmesi kullanır. Oyunlar ikinci bir tema motoru kurmak yerine semantik alias kullanmalıdır.

Tema; renk, spacing, radius, typography, opacity, motion, elevation, touch target, kontrol geometrisi ve surface tanımlarını değiştirebilir. Gameplay mekaniğini değiştiremez.

Dış tema paketi:

```text
/theme/theme.json
/theme/assets/...
```

Data-only olmalıdır. QML, JavaScript, native library ve executable tema paketi içinde bulunmamalıdır.

Örnek:

```qml
property color warningColor: GameTheme.color("color.danger")
property real hudGap: GameTheme.number("alias.gameHud.gap")
property var tileSurface: GameTheme.surface("surface.gameTile")
```

Eksik token/surface için built-in tema fallback sağlar. Aynı anda yalnız bir tema aktiftir ve doğru binding kullanan QML’de tema değişimi restart gerektirmemelidir.
