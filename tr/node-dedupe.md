<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Yinelenenleri kaldır

‹ Önceki: [Sırala](node-sort) | Sonraki: [Köşeleri kaynakla](node-weld-vertices) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-dedupe.png" width="60" alt="Yinelenenleri kaldır düğüm simgesi">&nbsp;&nbsp;&nbsp;Yinelenenleri kaldır (düğüm)</h1>

*İşlevsel olarak özdeş yinelenen şekilleri kaldırır (aynı şekil, aynı yer, bir tolerans içinde), ilkini korur; örn.*

<p align="center"><a href="../images/tr/diagrams/node-dedupe-effect.png"><img src="../images/tr/diagrams/node-dedupe-effect.png" width="440" alt="Üzerinde hayalet bir kopyası kaldırılan bir L şekli, artı ayrı, korunan bir şekil — özdeş kopyalar atılır, ilki korunur."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-dedupe.png"><img src="../images/tr/diagrams/node-dedupe.png" width="334" alt="Yinelenenleri kaldır düğüm şeması"></a></p>

bir Döndür'ün bir desenin simetrisinde bıraktığı çakışan kopyalar

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Yinelenenleri kaldır


## Girişler

- **Geometri** (herhangi) — yinelenen şekillerin atılacağı akış.
- **Tolerans** (sayı) — iki şeklin ne kadar yakın olursa özdeş sayılacağı.

## Çıkışlar

- **Geometri** (herhangi) — yinelenenleri kaldırılmış geometri.
