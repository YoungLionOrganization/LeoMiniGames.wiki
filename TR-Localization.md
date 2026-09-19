<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Localization -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Yerelleştirme

## Runtime

`GameI18n` locale değerlerini normalize eder ve şu sırayı kullanır:

```text
requested locale
→ base language
→ package default locale
→ English
→ fallback/key
```

v0.7.0 kaynak ağacında 23 locale bulunur:

`ar, az, de, el, en, es, fa, fr, hi, id, it, ja, ko, nl, pl, pt, ru, sv, tr, uk, vi, zh_cn, zh_tw`.

Her dilde her stringin aynı coverage’a sahip olduğu varsayılmamalıdır.

## Oyunlar için

- user-visible metni hardcode etme;
- `%1` gibi placeholder’ları koru;
- uzun metin, wrap ve küçük ekranı test et;
- CJK/Cyrillic/RTL farklarını dikkate al;
- init sırasından dolayı fallback’ta takılı kalan binding’leri test et;
- kritik metinlerde gerçek fallback ver.

## Wiki için

Wiki filename sözleşmesi sabittir:

```text
EN-Architecture.md
TR-Architecture.md
AZ-Architecture.md
```

Sayfanın başlığı çevrilebilir; page ID çevrilmez. Çeviri yoksa İngilizceye fallback verilir.
