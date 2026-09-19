<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Developer-Lab -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Developer Mode ve Developer Lab

Developer Lab local RCC geliştirme/test için kullanılmalıdır.

Kontrol etmesi gerekenler: package ID/version, API version, required capability, manifest, entry point, RCC mount yapısı, localization/save deklarasyonları, native istekleri ve QML diagnostics.

Local RCC session cache’e alınır; normal installed-content veritabanına sessizce yazılmamalı ve aynı ID’de kurulu paketi kalıcı olarak shadow etmemelidir.

Local manifest Verified/Official/Native/L3 yetkisi vermez.

Hata ayıklarken önce ilk gerçek parse/load/runtime hatasını düzelt, tekrar çalıştır, sonra ikincil hatalara bak.
