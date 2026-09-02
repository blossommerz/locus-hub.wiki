<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Uzunluk

‹ Önceki: [Mesafe](node-distance) | Sonraki: [Açı](node-angle) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-length.png" width="60" alt="Uzunluk düğümü simgesi">&nbsp;&nbsp;&nbsp;Uzunluk (düğüm)</h1>

*Girdi eğrilerinin toplam uzunluğu: bir doğru parçası, bir yay ya da bütün bir konturun çevresi (doğru + yay parçaları toplanır).*

<p align="center"><a href="../images/tr/diagrams/node-length-effect.png"><img src="../images/tr/diagrams/node-length-effect.png" width="440" alt="Dalgalı bir kontur, toplam uzunluğu vurgu renginde bir değer olarak okunuyor, 41,2 mm."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-length.png"><img src="../images/tr/diagrams/node-length.png" width="334" alt="Uzunluk düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Uzunluk


## Girişler

- **Geometri** (herhangi) — ölçülecek eğri geometrisi.

## Çıkışlar

- **Uzunluk** (sayı) — girdi eğrilerinin toplam uzunluğu (doğru parçaları + yaylar toplanır), **mm** cinsinden.

## Uzunluk neyi ölçer

**Uzunluk**, geometrideki her eğri parçasının uzunluğunu toplar, dolayısıyla ona ne verirsen ona uyum sağlar:

- **Bir doğru parçası** — uçları arasındaki düz mesafe.
- **Bir yay** — gerçek yay uzunluğu (yarıçap × taranan açı).
- **Bütün bir kontur** — tüm doğru ve yay parçalarının toplam çevresi (kapalı bir konturda kapanış kenarı dahil).

Serbest noktalar hiçbir katkı sağlamaz.
