<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Ölçekle

‹ Önceki: [Döndür](node-rotate) | Sonraki: [Simetri](node-mirror) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-scale.png" width="60" alt="Ölçekle düğüm simgesi">&nbsp;&nbsp;&nbsp;Ölçekle (düğüm)</h1>

*Geometriyi bir merkez etrafında tekdüze bir çarpanla yeniden boyutlandır (Merkez bağlı değilse kendi ağırlık merkezi); öğe başına görüntü güdümlü yarım tonlar için Ölçek'e bir Değer alanı bağlayın.*

<p align="center"><a href="../images/tr/diagrams/node-scale-effect.png"><img src="../images/tr/diagrams/node-scale-effect.png" width="500" alt="Ölçekle efekti: bir merkez noktasından büyütülmüş L şeklinde bir şekil, merkezden köşelerinden geçip ölçeklenmiş kopyaya uzanan izdüşüm ışınlarıyla."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-scale.png"><img src="../images/tr/diagrams/node-scale.png" width="334" alt="Ölçekle düğüm şeması"></a></p>

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Ölçekle


## Girişler

- **Geometri** (herhangi) — yeniden boyutlandırılacak şekil.
- **Merkez** (nokta) — etrafında ölçeklenecek pivot; bağlı değilse geometrinin kendi ağırlık merkezine varsayılır.
- **Ölçek** (herhangi) — çarpan; tüm geometri için bir sayı, her öğeyi yerinde boyutlandırmak için bir değer alanı, ya da bir **liste** (öğe başına bir çarpan).

## Çıkışlar

- **Geometri** (herhangi) — yeniden boyutlandırılmış geometri.

## Ölçek girişi — sayı mı, alan mı

- **Bir sayı** — tüm geometri, **Merkez** noktası etrafında (Merkez bağlı değilse kendi ağırlık merkezi etrafında) o çarpanla ölçeklenir.
- **Bir değer alanı** — her öğe, orada aldığı alan değeriyle kendi ağırlık merkezi etrafında **yerinde** ölçeklenir (Merkez yok sayılır). Bu, görüntü güdümlü yarım tonun kanonik yöntemidir: şekiller tona göre büyür ve küçülür.

## İlgili

- **Modelleme görünümünde:** [Ölçek](transform-scale) — aynı ölçeklendirmeyi doğrudan tuval üzerinde uygula.
