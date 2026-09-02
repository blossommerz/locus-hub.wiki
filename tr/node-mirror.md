<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › Simetri

‹ Önceki: [Ölçekle](node-scale) | Sonraki: [Ofset](node-offset) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-mirror.png" width="60" alt="Simetri düğümü simgesi">&nbsp;&nbsp;&nbsp;Simetri (düğüm)</h1>

*Geometriyi Eksen başı → Eksen sonu boyunca bir eksen doğrusuna göre yansıt; Orijinali koru, orijinali simetrinin yanında tutar.*

<p align="center"><a href="../images/tr/diagrams/node-mirror-effect.png"><img src="../images/tr/diagrams/node-mirror-effect.png" width="520" alt="Simetri etkisi: bir girdi şekli eksen boyunca yansıtılarak yönü ters çevrilmiş ikizine dönüşüyor — orijinal nötr mürekkeple, yansıma vurgu renginde, eksen, Eksen başı'ndan Eksen sonu'na uzanıyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-mirror.png"><img src="../images/tr/diagrams/node-mirror.png" width="334" alt="Simetri düğümü şeması"></a></p>

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ Simetri


## Girişler

- **Geometri** (herhangi) — yansıtılacak şekil.
- **Eksen Doğru Parçası** (herhangi) — üzerinden yansıtılacak bir doğru parçası; bunu *ya da* aşağıdaki iki Eksen noktasını kabla. Kablolu bir doğru parçası noktalara göre önceliklidir.
- **Eksen başı** (nokta) — hiçbir Eksen Doğru Parçası kablolu değilken kullanılan, simetri eksenini tanımlayan birinci nokta; varsayılan olarak başlangıç noktasıdır.
- **Eksen sonu** (nokta) — simetri eksenini tanımlayan ikinci nokta; varsayılan olarak Y eksenidir.
- **Orijinali koru** (açık/kapalı) — orijinali de simetriyle birlikte tutar.

## Çıkışlar

- **Geometri** (herhangi) — yansıtılmış kopya (Orijinali koru açıkken orijinaliyle birlikte), her biri kendi grubunda.

## İlgili

- [MirrorVariant](node-mirrorvariant) — her kopyada tek bir sabit şekil yerine bir Koleksiyon'un farklı bir üyesini yansıt.
- [Dönüştür düğümleri](nodes-transform)
