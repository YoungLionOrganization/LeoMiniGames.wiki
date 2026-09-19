<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Architecture -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Mimari

## Genel yapı

```text
                         LeoMiniGames Shell
                                |
          +---------------------+--------------------+
          |                     |                    |
    Built-in pluginler     Kurulu RCC         Developer RCC
          |                     |               session-only
          +---------------------+--------------------+
                                |
                       Game Host / Runtime
                                |
  Theme | I18n | Save | Audio | Haptics | Input | Lifecycle
  Stats | Achievements | Events | Random | Resources | Diagnostics
                                |
                       game-scoped facade
                                |
                       External QQmlEngine
```

Shell global ayarları, paket kurulumunu, güven bilgisini, dosya konumlarını ve lifecycle’ı yönetir. Dış QML paketlerine ham uygulama internalları verilmez.

## Persistence katmanları

- global uygulama tercihleri → `SettingsManager` / QSettings;
- oyun tercihleri → `GameSettings`;
- oyun ilerlemesi → `GameSave`;
- istatistik → `GameStats`;
- achievement → `Achievements`.

## Compatibility

v0.7.0; modern metadata’sı olmayan v0.5/v0.6 paketlerini, namespace içinde kalan eski RCC prefix’ini ve eski servis adlarını scoped adapter’larla destekler.

## Güven

Publisher/Native yetkisi manifestten gelmez. Trust provenance host/backend tarafında çözülür.
