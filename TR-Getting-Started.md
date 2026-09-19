<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Getting-Started -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Başlangıç

## Oyuncular için

Platformuna uygun resmi build’i kur, LeoMiniGames’i aç ve Library’den dahili ya da kurulu bir oyun seç. Dahili oyunlar çevrimdışı çalışacak şekilde tasarlanmıştır. Katalog içeriği ağ bağlantısı varken indirilebilir.

İlk açılışta dil, ses ve animasyon ayarlarını kontrol et. Ses backend’i yoksa oyun çökmemeli; Qt Multimedia opsiyoneldir.

## Geliştiriciler için

Host uygulamasını derlemek için CMake 3.21+, C++20 toolchain ve Qt 6.5+ gerekir. RCC tabanlı oyun/mod geliştirmek için esas olarak QML/JavaScript kaynakları ve Qt `rcc` aracı gerekir.

Yeni RCC paketlerinde dahili prefix `/` kullanılmalıdır. Host paketi `qrc:/mods/<id>/` altına mount eder.

Örnek:

```text
my_game/
  manifest.json
  Main.qml
  assets/
  i18n/
  mod.qrc
```

Local test için doğrudan kurulum veritabanını bozmak yerine Developer Lab kullan.
