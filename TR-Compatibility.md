<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Compatibility -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Geriye dönük uyumluluk

v0.7.0 üç yolu destekler:

1. `api_version` olmayan v0.5/v0.6 legacy paket;
2. namespace-contained eski `/mods/<id>` RCC prefix’i;
3. açık API/capability negotiation kullanan v0.7 paket.

Compatibility’nin amacı çalışan public sözleşmeyi korumaktır. Private/unsafe host internallarını geri açmak değildir.

Migration sırası:

1. eski paketi mümkünse değiştirmeden çalıştır;
2. compatibility warning’lerini kaydet;
3. modern servislere aşamalı geç;
4. save, i18n, theme, audio, input ve lifecycle regresyonlarını test et;
5. compatibility yolunu ancak açık deprecation politikası ve yeterli geçiş süresi sonrası kaldır.
