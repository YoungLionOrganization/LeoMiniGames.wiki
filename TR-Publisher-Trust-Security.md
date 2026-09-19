<!-- LMG-WIKI: v0.7.0 | locale=TR | page=Publisher-Trust-Security -->
> **LeoMiniGames Wiki · v0.7.0** · [TR Home](TR-Home) · [Languages](Languages) · [v0.7.0](TR-Version-0.7.0)

# Publisher güveni ve güvenlik

Publisher güveni paketin kendi manifestinden gelmez. Official, Verified ve Native/L3 gibi durumlar authoritative katalog/backend veya yerel güven metadata’sından çözülür.

RCC mount öncesi ID, entry, namespace, boyut/hash ve compatibility modu doğrulanır. Eski `/mods/<id>` prefix’i yalnız kendi namespace’i içinde kalıyorsa desteklenir.

Dış QML ayrı engine’de ve scoped servislerle çalışır. Compatibility; package manager, raw filesystem, global security settings, arbitrary native loading veya başka oyunun save/settings alanını açmamalıdır.

Native/L3 ayrıca incelenir ve yetkilendirilir. Local Developer RCC de bu güven sınırını atlayamaz.
