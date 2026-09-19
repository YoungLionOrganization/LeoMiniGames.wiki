<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Troubleshooting -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Sorun giderme

## Paket açılmıyor

Sırasıyla manifest parse, ID/namespace, entry QML, RCC prefix, import, missing QRC resource ve Developer Lab diagnostics kontrol et.

## PC’de çalışıyor, Android’de bozuk

Resource URL/case, audio backend, touch input, safe area ve lifecycle/background farklarını incele.

## Save eksik

Her persistent field için şu zinciri doğrula:

```text
state → set → save → disk → reload → load → restore
```

Önemli işlemden hemen sonra app’i background/close ederek test et.

## Dil fallback’ta kalıyor

Key parity, locale normalize, plugin default locale ve init sırasını kontrol et. Boş stringi çeviri sayma.

## İlk tıklama çalışmıyor

Transition gate, focus, üst üste handler/MouseArea ve ilk eventi tüketen state koşullarını kontrol et.

## CI geçti ama runtime bozuk

Static/CI PASS gerçek cihaz testi değildir. Gerçek runtime logunu ve QML diagnostic’i topla.
