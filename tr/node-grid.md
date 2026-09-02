<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Izgara

‹ Önceki: [Çokgen](node-polygon) | Sonraki: [Üçgen Izgara](node-triangular-grid) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-grid.png" width="60" alt="Izgara düğümü simgesi">&nbsp;&nbsp;&nbsp;Izgara (düğüm)</h1>

*Noktalardan oluşan parametrik bir dikdörtgen kafes.*

<p align="center"><a href="../images/tr/diagrams/node-grid-effect.png"><img src="../images/tr/diagrams/node-grid-effect.png" width="500" alt="Izgara düğümü, Sayım X ile Sayım Y'ye bir kafes üretir; yatayda Boşluk X, dikeyde Boşluk Y ile aralanmış. Doğru Parçaları çıkışı, kafes boyunca satır ve sütun doğrularını çizer."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-grid.png"><img src="../images/tr/diagrams/node-grid.png" width="360" alt="Izgara düğümü şeması"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Izgara

Dört sayı — iki sayım ve iki boşluk — bir dikdörtgen kafesi tanımlar. Her biri bir giriş **portu**dur: hiçbir şey kablolu değilken düzenlenebilir bir değer gösterir, ya da bir [Kaydırıcı](node-slider) tarafından yönlendirilebilir, böylece ızgara canlı olarak yeniden boyutlanır. **İki çıkışı** vardır: **Noktalar**, çıplak kafes (bunu bir [Çember: Merkez + Yarıçap](node-circle-center-radius)'a merkez olarak, bir dikdörtgenin köşelerine, ya da doğrudan Gerçekleştir'e besle), ve **Doğru Parçaları**, aynı kafesin satır ve sütun doğrularıyla çizilmiş hâli.

## Girişler

- **Sayım X** (sayı) — kaç sütun.
- **Sayım Y** (sayı) — kaç satır.
- **Boşluk X** (sayı) — noktalar arası yatay boşluk, **mm** cinsinden.
- **Boşluk Y** (sayı) — noktalar arası dikey boşluk, **mm** cinsinden.

## Çıkışlar

- **Noktalar** (nokta) — kafesin çıplak noktaları.
- **Doğru Parçaları** (eğri) — kafes boyunca satır ve sütun doğruları.
