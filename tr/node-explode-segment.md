<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Doğru Parçasını Ayrıştır

‹ Önceki: [Veri](nodes-data) | Sonraki: [Doğruyu Ayrıştır](node-explode-line) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1>Doğru Parçasını Ayrıştır (düğüm)</h1>
<!-- icon pending: ../images/icons/node-explode-segment.png — Blossom to design + upload -->

*Bir doğru parçasının iki ucu (Başlangıç, Bitiş).*

<p align="center"><a href="../images/tr/diagrams/node-explode-segment-effect.png"><img src="../images/tr/diagrams/node-explode-segment-effect.png" width="460" alt="Nötr bir doğru parçası, iki ucu vurgu renkli noktalar olarak çıkarılmış: Başlangıç ve Bitiş."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-explode-segment.png"><img src="../images/tr/diagrams/node-explode-segment.png" width="334" alt="Doğru Parçasını Ayrıştır düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Doğru Parçasını Ayrıştır

> [!NOTE]
> **Giriş bir joker karakterdir.** Soketi doğru parçası/eğri (yeşil) değil, `herhangi` (gri) türündedir. Her Ayrıştır düğümü `herhangi` geometri alır ve adının işaret ettiği parçaları çeker — bu, bir düğümün çıkış soketlerinin tanımlandığı anda sabitlenmesinin bir sonucudur. Böylece karışık geometri besleyip yalnızca doğru parçalarının uç noktalarını geri alabilirsiniz. *(Doğru Parçasını Ayrıştır'ın doğru-parçası-olmayan girişi bunun yerine reddetmesi gerekip gerekmediği inceleniyor — [#162](https://github.com/blossommerz/locus-hub/issues/162).)*

## Girişler

- **Doğru Parçası** (herhangi) — ayrıştırılacak doğru parçası.

## Çıkışlar

- **Başlangıç** (nokta) — doğru parçasının ilk ucu.
- **Bitiş** (nokta) — doğru parçasının diğer ucu.
