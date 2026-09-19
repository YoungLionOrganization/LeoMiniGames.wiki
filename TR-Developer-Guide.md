<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Developer-Guide -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Geliştirici rehberi

## Temel ilke

Host bir servisi zaten sağlıyorsa paket içinde ikinci bir tema/save/global settings sistemi kurma. LeoMiniGames ile entegrasyonun ana avantajı ortak servis katmanıdır.

## Dış QML

- QtQuick / QtQuick.Controls ve public context servislerini kullan.
- Private `LeoMiniGames` QML modülünü import etme.
- Raw host path’lerine güvenme.
- Audio/haptics gibi opsiyonel özellikleri fail-safe kullan.
- Desktop + mobil input tasarla.
- Safe area, küçük ekran, geniş desktop ve uzun çevirileri test et.

## Save

Tercihler `GameSettings`, ilerleme `GameSave` ile tutulur. Önemli işlem sonrasında save et; background/close lifecycle sınırlarını ciddiye al.

## i18n ve tema

User-visible metinleri hardcode etme. `GameI18n` fallback zincirini kullan. Görsel değerlerde `GameTheme` semantik alias’larını tercih et.

## Performans

Her frame büyük JS hesapları, gereksiz Timer, görünmeyen animation, sürekli model rebuild ve aşırı effect kullanımından kaçın. Offline progression’ı toplu hesapla.

Publish öncesi RCC path, manifest, assets, i18n, save, audio ve version tutarlılığını validator ile kontrol et.
