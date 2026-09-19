<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Audio-Haptics-Input -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Audio, haptics ve input

Qt Multimedia opsiyoneldir. Audio backend veya codec yoksa oyun çalışmaya devam etmelidir. Desktop’ta çalışan bir dosya/RCC URL’sinin Android/iOS’ta aynı şekilde çalışacağını varsayma.

Haptics host servisi üzerinden kullanılmalı; unsupported platformda no-op olmalı.

Input’ta action tabanlı `GameInput` tercih edilir. Desktop için mouse + keyboard, mobil için tap/swipe/drag düşün. Kontrol hedefleri yeterince büyük, safe-area aware ve transition sırasında state’i bozmayacak biçimde olmalıdır.

Tek çözünürlüğe göre UI yapma; küçük telefon, geniş desktop, high DPI ve uzun çeviri testleri yap.
