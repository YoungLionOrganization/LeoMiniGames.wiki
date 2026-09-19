<!-- LMG-WIKI: v0.7.0 | locale=TR | page=RCC-Package-Format -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# RCC paket formatı

## Yeni paketler

```text
RCC internal prefix: /
manifest.json
Main.qml
assets/
i18n/
```

`example_game` çalışma anında:

```text
qrc:/mods/example_game/manifest.json
qrc:/mods/example_game/Main.qml
qrc:/mods/example_game/assets/...
```

Yeni paketlerde `/mods/<id>` prefix’ini RCC içine gömme. Bu yalnız eski paketler için compatibility yoludur.

## Legacy prefix

Eski RCC zaten `/mods/<id>` içeriyorsa, tüm kaynaklar o namespace içinde kaldığı sürece desteklenebilir. `/themes`, `/i18n` gibi host alanlarına resource enjekte etmeye çalışan paket reddedilir.

## Manifest

Modern paket API version ve required capability bildirebilir. `api_version` olmaması legacy sinyalidir. Manifest içindeki Native/Verified isteği kendi başına yetki oluşturmaz.

Build örneği:

```text
rcc -binary mod.qrc -o <id>-<version>.rcc
```
