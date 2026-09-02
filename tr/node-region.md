<!-- breadcrumb -->
[Ana Sayfa](Home) › [Birleştir](nodes-combine) › Bölge

‹ Önceki: [Birleştir](nodes-combine) | Sonraki: [Birleşim](node-union) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-region.png, ../images/tr/diagrams/node-region.png -->
<h1><img src="../images/icons/node-region.png" width="60" alt="Bölge düğümü simgesi">&nbsp;&nbsp;&nbsp;Bölge (düğüm)</h1>

*Bir eğri kümesini dolu bir bölgeye kapat — modelin Bölge aracının düğüm ikizi.*

<p align="center"><a href="../images/tr/diagrams/node-region-effect.png"><img src="../images/tr/diagrams/node-region-effect.png" width="500" alt="Bölge düğümü, uçtan uca buluşan bir eğri kümesini dolu bir bölgeye kapatır, yaylar dahil (yaylar yay kalır). Kapanmayan eğriler — bir uçta boşluk bırakan açık bir çatı olarak gösterilir — atılır: kapalı olmamak, bölge olmamak demektir."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-region.png"><img src="../images/tr/diagrams/node-region.png" width="334" alt="Bölge düğümü diyagramı"></a></p>

**Kategori:** [Birleştir](nodes-combine) · **Ekle menüsü:** Birleştir ▸ Bölge

Region, düğüm grafiğinde kurduğunuz gevşek **eğrileri** — doğru parçaları ve yayları — alır ve uçtan uca buluşanları kapalı bir **bölgeye** kapatır, böylece mantıksal düğümleri besleyebilirler. Eğriler uçtan uca birleşmeli; kapanmayan açık uzantılar atılır ve **yaylar yay kalır** (örnekleme yok). Modelin [Bölge](regions-booleans) aracının düğüm biçimidir.

## Girişler

- **Geometry** (herhangi) — kapatılacak eğriler.

## Çıkışlar

- **Region** (bölge) — dolu bölge(ler).

## İlgili

- **Modelleme görünümünde:** [Bölge](combine-region) — aynı bölgeyi doğrudan tuval üzerinde kurun.
- [Birleşim](node-union) · [Kesişim](node-intersect) · [Fark](node-difference) — bunu mantıksal düğümlere besle.
- [Bölgeler ve mantıksallar](regions-booleans) · [Birleştir düğümleri](nodes-combine)
