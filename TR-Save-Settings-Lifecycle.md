<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Save-Settings-Lifecycle -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Save, settings ve lifecycle

Üç veri türünü karıştırma:

1. global app preference → `SettingsManager` / QSettings;
2. oyun preference → `GameSettings`;
3. ilerleme/state → `GameSave`.

`.lmgsave`; magic, CBOR header, game/version/schema metadata, UTC timestamp, SHA-256 ve CBOR payload içerir. `QSaveFile` atomic write sağlar; geçerli önceki save backup olarak korunabilir.

Schema migration zinciri eksikse eski save’i sessizce yeni schema gibi işaretlemek yerine fail-closed davranılır.

Background, close ve unload gerçek durability sınırlarıdır. Oyuncu bir işlem yaptıktan hemen sonra uygulama kapanırsa progress kaybolmamalıdır.

Offline progression için timestamp sakla, geçen zamanı toplu hesapla, gerekiyorsa cap uygula ve QML state’ini tek seferde güncelle.
