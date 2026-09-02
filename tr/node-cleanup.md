<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Temizle

‹ Önceki: [Köşeleri kaynakla](node-weld-vertices) | Sonraki: [Dış kenarları seç](node-select-outer-edges) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-cleanup.png" width="60" alt="Temizle düğüm simgesi">&nbsp;&nbsp;&nbsp;Temizle (düğüm)</h1>

*İğne/kıymık artıklarını kaldır: çakışan köşeleri kaynakla, çıkıntıları kaldır (neredeyse teğet bir mantıksal kırpmanın bıraktığı bıyıklar) ve minimum alanın altındaki konturları at.*

<p align="center"><a href="../images/tr/diagrams/node-cleanup-effect.png"><img src="../images/tr/diagrams/node-cleanup-effect.png" width="520" alt="İnce bir bıyık çıkıntısı olan dağınık bir çokgen, düzgün bir vurgu çokgenine temizlenmiş."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-cleanup.png"><img src="../images/tr/diagrams/node-cleanup.png" width="334" alt="Temizle düğüm şeması"></a></p>

Her geçiş açılıp/kapanır.

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Temizle


## Girişler

- **Geometri** (herhangi) — temizlenecek geometri.
- **Tolerans** (sayı) — kaynak/bıyık boyutu; ne kadar yakınlık çakışma sayılır.
- **Noktaları kaynakla** (açık/kapalı) — çakışan köşeleri birleştirir.
- **Çıkıntıları kaldır** (açık/kapalı) — iğne bıyıklarını ve taşan çıkıntıları geri çeker.
- **Çıkıntı** (sayı) — geri çekilecek en büyük taşma çıkıntısı.
- **Min Alan** (açık/kapalı) — minimum alanın altındaki konturları atar.
- **Alan** (sayı) — korunacak en küçük kontur alanı, **mm²** cinsinden.
- **Uçları köreltir** (açık/kapalı) — gerçek keskin sivri uçları düz olarak keser.
- **Körelt** (sayı) — her sivri ucun ne kadar geriye kırpılacağı.

## Çıkışlar

- **Geometri** (herhangi) — temizlenmiş geometri.

## İlgili

- **Modelleme görünümünde:** [Temizle](edit-cleanup) — aynı temizliği Düzen menüsünden çalıştır.
