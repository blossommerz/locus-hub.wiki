<!-- breadcrumb -->
[Ana Sayfa](Home) › [İlkeller](nodes-primitives) › Üçgen Izgara

‹ Önceki: [Izgara](node-grid) | Sonraki: [Yapı](nodes-construct) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-triangular-grid.png" width="60" alt="Üçgen Izgara düğümü simgesi">&nbsp;&nbsp;&nbsp;Üçgen Izgara (düğüm)</h1>

*Eşkenar üçgen bir nokta kafesi. (Tuvalde **Tri Grid** olarak gösterilir.)*

<p align="center"><a href="../images/tr/diagrams/node-triangular-grid-effect.png"><img src="../images/tr/diagrams/node-triangular-grid-effect.png" width="500" alt="Üçgen Izgara düğümü eşkenar üçgen bir kafes üretir: her satır yarım adım kaydırılmıştır ve eşkenar yüksekliğinde ayarlanmıştır, böylece her hücre eşkenar bir üçgendir. Tek bir Spacing tüm kafesi belirler. Segments çıkışı, ağ kenarlarını üç yönde de çizer."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-triangular-grid.png"><img src="../images/tr/diagrams/node-triangular-grid.png" width="360" alt="Üçgen Izgara düğümü diyagramı"></a></p>

**Kategori:** [İlkeller](nodes-primitives) · **Ekle menüsü:** İlkeller ▸ Tri Grid

[Izgara](node-grid) gibi, ama **tek** bir aralıkla: her satır yarım adım kaydırılmıştır ve eşkenar yüksekliğinde ayarlanmıştır, böylece her hücre eşkenar bir üçgendir. Izgara gibi **iki çıkışı** vardır: çıplak kafes olan **Points** ve üç yöndeki ağ kenarları olan **Segments**.

## Girişler

- **Count X** (sayı) — satır başına nokta sayısı.
- **Count Y** (sayı) — satır sayısı.
- **Spacing** (sayı) — tek adım, **mm** cinsinden; hem yatay adım hem de (eşkenar yüksekliği üzerinden) satır aralığı bundan türer.

## Çıkışlar

- **Points** (nokta) — çıplak üçgen kafes.
- **Segments** (eğri) — ağ kenarları, üç yönde.
