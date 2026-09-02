<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Aralığı Koru

‹ Önceki: [Her N'inciyi Koru](node-filter-by-index) | Sonraki: [Desene Göre Koru](node-keep-by-pattern) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-keep-range.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-keep-range.png" width="60" alt="Aralığı Koru düğümü simgesi">&nbsp;&nbsp;&nbsp;Aralığı Koru (düğüm)</h1>

*Öğelerin bitişik bir dizisini konuma göre koruyun; gerisi Reddedilenler'e gider.*

<p align="center"><a href="../images/tr/diagrams/node-keep-range.png"><img src="../images/tr/diagrams/node-keep-range.png" width="334" alt="Aralığı Koru düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Aralığı Koru

## Girişler

- **Geometri** (herhangi) — dilimlenecek liste.
- **Başlangıç** (sayı, düzenlenebilir — varsayılan 0) — korunacak ilk dizin (0 tabanlı; **negatif sondan sayar**).
- **Adet** (sayı, düzenlenebilir — varsayılan 0) — Başlangıç'tan itibaren kaç öğe korunacağı. **0 ya da daha az, sona kadar korur.**

## Çıkışlar

- **Korunanlar** (herhangi) — Başlangıç'tan Başlangıç + Adet'e kadar bitişik dizi.
- **Reddedilenler** (herhangi) — o dizinin dışındaki her öğe, canlı olarak — böylece stillendirebilir ya da yeniden kullanabilirsiniz.

## Aralığı Koru ne işe yarar

Aralığı Koru, bir listeden konuma göre bir **dilim** alır — Başlangıç'tan Başlangıç + Adet'e kadar olan öğeler. Başlangıç sondan sayabilir (−1 son öğedir) ve **Adet 0 (ya da daha az) "sona kadar" anlamına gelir**, böylece `Başlangıç 3, Adet 0` üçüncü öğeden itibaren her şeyi korur. Her iki çıkış da canlı kalır, bu yüzden düşürdüğünüz öğeler kaybolmaz — onları farklı stillendirin ya da başka yere yönlendirin.

Koru ailesinin bitişik-blok üyesidir: [Her N'inciyi Koru](node-filter-by-index) bir adımla seyreltir, [Desene Göre Koru](node-keep-by-pattern) bir maskeyle seçer, Aralığı Koru ise sağlam bir blok alır.

## İlgili

- [Her N'inciyi Koru](node-filter-by-index) — bir blok yerine her N'inci öğeyi koruyun
- [Desene Göre Koru](node-keep-by-pattern) — bir metin maskesine ya da dizin listesine göre öğeleri koruyun
- [Dizindeki Öğe](node-item-at-index) — bir dizi yerine tek bir öğe çekin
- [Listeler ve koleksiyonlar](lists-collections) — bir listenin tek bir kablo üzerinde nasıl ilerlediği
