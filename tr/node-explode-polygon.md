<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Dikdörtgeni / Çokgeni Ayrıştır

‹ Önceki: [Çemberi Ayrıştır](node-explode-circle) | Sonraki: [Köşeler](node-vertices) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1>Dikdörtgeni / Çokgeni Ayrıştır (düğüm)</h1>
<!-- icon pending: ../images/icons/node-explode-polygon.png — Blossom to design + upload -->

*Kapalı bir şeklin köşe noktaları ve kenar doğru parçaları.*

<p align="center"><a href="../images/tr/diagrams/node-explode-polygon-effect.png"><img src="../images/tr/diagrams/node-explode-polygon-effect.png" width="460" alt="Köşe noktalarına ve kenar doğru parçalarına ayrıştırılmış bir dikdörtgen, ikisi de vurgu renginde."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-explode-polygon.png"><img src="../images/tr/diagrams/node-explode-polygon.png" width="334" alt="Dikdörtgeni / Çokgeni Ayrıştır düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Dikdörtgeni / Çokgeni Ayrıştır


Bir dikdörtgeni, kareyi veya düz kenarlı başka bir kapalı şekli parçalarına ayırır: her köşe bir nokta, her kenar kendi doğru parçası olarak.

> [!NOTE]
> Giriş soketi `herhangi` (gri joker karakter) türündedir, şekle özgü değildir — tüm Ayrıştır ailesinin neden bu şekilde çalıştığı için bkz. [Doğru Parçasını Ayrıştır](node-explode-segment).

## Girişler

- **Şekil** (herhangi) — parçalarına ayrıştırılacak kapalı şekil.

## Çıkışlar

- **Köşeler** (nokta) — şeklin köşe noktaları.
- **Kenarlar** (eğri) — her kenar kendi doğru parçası olarak.
