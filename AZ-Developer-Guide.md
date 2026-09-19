<!-- LMG-WIKI: v0.7.0 | locale=AZ | page=Developer-Guide -->
> **LeoMiniGames Wiki · v0.7.0** · [AZ Home](AZ-Home) · [Languages](Languages) · [v0.7.0](AZ-Version-0.7.0)

# Developer bələdçisi

Host-un verdiyi Theme, Save, I18n, Audio, Haptics, Input və Lifecycle servisələrini təkrar yaratma. QML/JS paketini mümkün qədər host service contract-ına bağla.

User-visible mətnləri hardcode etmə. `GameI18n` istifadə et. UI-ni desktop + mobile, safe area, uzun tərcümə və zəif Android cihazları üçün test et.

Progress üçün `GameSave`, preference üçün `GameSettings` istifadə et. Background/close zamanı state itirməmək üçün lifecycle save yollarını yoxla.

Daha ətraflı: [English Developer Guide](EN-Developer-Guide).
