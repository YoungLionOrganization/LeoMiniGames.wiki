<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Content-System -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Oyunlar, modlar, temalar ve plugin seviyeleri

Plugin seviyesi kalite puanı değil, **capability/güven sınırıdır**.

| İçerik | Biçim | Model |
|---|---|---|
| Built-in oyun | C++/Qt plugin | Host ile gelir |
| L1 | RCC/QML/JS | Legacy/basic sandbox |
| L2 | RCC/QML/JS + host servisleri | Modern sandbox |
| Tema | data-only RCC | Theme runtime |
| Developer RCC | local RCC | Session-only |
| L3 / Native | C++/Qt | İncelenmiş ve açıkça yetkilendirilmiş |

L1 küçük ve self-contained oyunlar için uygundur. L2 GameSave, GameSettings, input, audio, i18n, theme, lifecycle, stats, achievements, random, clock ve event servisleriyle daha geniş oyunları destekler. L3 ağır simülasyon veya onaylı native ihtiyaçlar içindir.

L3 “sistemde her şeye erişim” anlamına gelmez. Dosya sistemi, process, ABI, dependency ve platform izinleri ayrıca sınırlandırılabilir.

Tema paketleri yalnız sunumu değiştirmelidir; skor, RNG, ekonomi, zorluk gibi oyun kurallarını değiştirmemelidir.
