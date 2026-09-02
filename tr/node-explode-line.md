<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Doğruyu Ayrıştır

‹ Önceki: [Doğru Parçasını Ayrıştır](node-explode-segment) | Sonraki: [Işını Ayrıştır](node-explode-ray) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1>Doğruyu Ayrıştır (düğüm)</h1>
<!-- icon pending: ../images/icons/node-explode-line.png — Blossom to design + upload -->

*Sonsuz bir doğrunun iki tanımlayıcı noktası (Nokta 1, Nokta 2).*

<p align="center"><a href="../images/tr/diagrams/node-explode-line-effect.png"><img src="../images/tr/diagrams/node-explode-line-effect.png" width="460" alt="Sonsuz bir doğru, iki tanımlayıcı noktası vurgu renkli noktalar olarak çıkarılmış, Nokta 1 ve Nokta 2, doğru bunların ötesine uzanıyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-explode-line.png"><img src="../images/tr/diagrams/node-explode-line.png" width="334" alt="Doğruyu Ayrıştır düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Doğruyu Ayrıştır


Sonsuz bir yapı doğrusu, iki tanımlayıcı noktasının çok ötesine çizilir, ama onları hatırlar — Doğruyu Ayrıştır o **orijinal** iki noktayı döndürür, uzak-uzatılmış uçları değil. (Bir doğrunun saklı tanımlayıcı noktaları yoksa, çizilen uçlara geri döner.)

> [!NOTE]
> Giriş soketi `herhangi` (gri joker karakter) türündedir, doğruya özgü değildir — tüm Ayrıştır ailesinin neden bu şekilde çalıştığı için bkz. [Doğru Parçasını Ayrıştır](node-explode-segment).

## Girişler

- **Doğru** (herhangi) — ayrıştırılacak sonsuz doğru.

## Çıkışlar

- **Nokta 1** (nokta) — doğrunun birinci tanımlayıcı noktası.
- **Nokta 2** (nokta) — doğrunun ikinci tanımlayıcı noktası.
