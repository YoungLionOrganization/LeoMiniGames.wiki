<!-- LMG-WIKI: v0.7.0 | locale=TR | page=User-Guide -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Kullanıcı rehberi

## Library

Dahili oyunlarla market/katalogdan gelen dış paketler aynı arayüzde gösterilebilir; fakat çalışma modeli aynı değildir. Bir RCC paketinin kurulması onu native plugin yapmaz.

## Ayarlar ve save

Uygulama tercihleri host ayarlarında tutulur. Oyun içi tercihleri `GameSettings`, ilerleme ve kalıcı oyun durumu `GameSave` yönetir. Level, coin, inventory, quest/world state gibi verileri normal ayara yazma.

## Temalar

Aynı anda yalnız bir tema aktiftir. Tema görünümü yönetir; gameplay kurallarını değil.

## Uyumluluk

v0.7.0 eski içerikleri sırf `api_version` alanı yok diye reddetmez. Ancak compatibility, eskiden erişilebilen özel/tehlikeli host iç yapılarının yeniden açılması anlamına gelmez.

Sorun yaşarsan [Sorun Giderme](TR-Troubleshooting) sayfasını kullan.
