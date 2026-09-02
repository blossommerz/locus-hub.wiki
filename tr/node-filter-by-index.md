<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Her N'inciyi Koru

‹ Önceki: [Alana Göre Koru](node-filter-by-area) | Sonraki: [Aralığı Koru](node-keep-range) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-filter-by-index.png" width="60" alt="Her N'inciyi Koru düğümü simgesi">&nbsp;&nbsp;&nbsp;Her N'inciyi Koru (düğüm)</h1>
<!-- Renamed "Filter by Index" → "Keep Every Nth" (v0.1.33x). Page slug/filename kept as node-filter-by-index to preserve inbound links; type id is still filterByIndex. Icon (Vera, 2026-08-25) reuses the filterByIndex glyph. -->

*Her N'inci öğeyi koruyun, gerisini reddedin — Her, adımı belirler, Kayma fazı belirler. Her iki çıkış da canlıdır.*

<p align="center"><a href="../images/tr/diagrams/node-filter-by-index-effect.png"><img src="../images/tr/diagrams/node-filter-by-index-effect.png" width="460" alt="0'dan 7'ye dizinlenmiş sekiz öğeli bir liste. Her 2 ve Kayma 0 ile, Korunanlar çıkışı 0, 2, 4, 6 öğelerini tutar (vurgu renginde gösterilir) ve Reddedilenler çıkışı 1, 3, 5, 7 öğelerini tutar (hayalet olarak gösterilir) — iki çıkış listeyi konuma göre bölüştürür ve hiçbiri kaybolmaz."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-filter-by-index-grid-effect.png"><img src="../images/tr/diagrams/node-filter-by-index-grid-effect.png" width="520" alt="0'dan 35'e okuma sırasında dizinlenmiş 36 öğelik yan yana iki 6x6 ızgara. Her 4 ile, sol ızgara Korunanlar öğelerini (0, 4, 8, 12, …, 32) vurgu renginde vurguluyor; sağ ızgara bunların tam tümleyeni olan Reddedilenler öğelerini nötr renkte vurguluyor. Her ızgaradaki hayalet hücreler o çıkışın neyi düşürdüğünü gösteriyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-filter-by-index.png"><img src="../images/tr/diagrams/node-filter-by-index.png" width="334" alt="Her N'inciyi Koru düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Her N'inciyi Koru


Her öğeyi listedeki konumuna göre **Korunanlar**'a ya da **Reddedilenler**'e yönlendirir. **Her**, adımı belirler — Her 2, bir öğe atlayarak korur, Her 3, üçte birini korur. **Kayma**, fazı kaydırır, böylece desen farklı bir öğeden başlayabilir; sarmalanır, bu yüzden negatif bir Kayma da aralıkta kalır. **Reddedilenler** de canlı bir çıkış olduğundan, düşen öğeleri kaybetmek yerine farklı stillendirebilirsiniz.

Her ve Kayma, düğüm yüzünde satır içinde düzenlenebilir — çift tıklayın ve yazın, kablo gerekmez.

## Girişler

- **Geometri** (herhangi) — konuma göre filtrelenecek öğe listesi.
- **Her** (sayı, düzenlenebilir — varsayılan 2)
- **Kayma** (sayı, düzenlenebilir — varsayılan 0)

## Çıkışlar

- **Korunanlar** (herhangi) — her N'inci konumdaki öğeler
- **Reddedilenler** (herhangi) — aradaki öğeler
