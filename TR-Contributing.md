<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Contributing -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Katkı ve wiki bakımı

Teknik sözleşme değiştiğinde önce kanonik İngilizce sayfayı güncelle. Çeviride aynı page ID’yi koru.

```text
python tools/validate_wiki.py
```

API adı, manifest field veya code identifier çevirme.

Güvenlik, lisanslama, publisher trust ve API contract sayfalarının çevirisini human review olmadan “tam” sayma. Emin değilsen İngilizce fallback bırak.

Dokümantasyonda davranışın hangi sürüme ait olduğunu, legacy olup olmadığını ve platform doğrulamasının CI mı gerçek cihaz mı olduğunu açık yaz.
