<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Kaydır

‹ Önceki: [Ters çevir](node-reverse) | Sonraki: [Sırala](node-sort) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-shift.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-shift.png" width="60" alt="Kaydır düğüm simgesi">&nbsp;&nbsp;&nbsp;Kaydır (düğüm)</h1>

*Bir listenin sırasını bir miktar kadar döngüsel olarak döndür.*

<p align="center"><a href="../images/tr/diagrams/node-shift.png"><img src="../images/tr/diagrams/node-shift.png" width="334" alt="Kaydır düğüm şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Kaydır

## Girişler

- **Geometri** (herhangi) — döndürülecek liste.
- **Miktar** (sayı, düzenlenebilir — varsayılan 1) — kaç yer döndürüleceği. **Pozitif, öndeki öğeleri sona taşır**; döngüseldir, hiçbir şey kaybolmaz.

## Çıkışlar

- **Geometri** (herhangi) — aynı öğeler, döndürülmüş sırada.

## Kaydır ne işe yarar

Bir listeyi hiçbir şeyi düşürmeden döngüye sokar: **Miktar 1** ile, 0. öğe sona taşınır, 1. öğe ilk sıraya geçer ve böyle döngüsel olarak devam eder. Dizin güdümlü bir deseni **yeniden fazlandırmak** için, ya da bir [Yerleştir](node-place) veya varyant düğümünün dizin dizine okuduğu iki listeyi hizalamak için kullanın — eşleşme oturana kadar birini itin.

## İlgili

- [Ters çevir](node-reverse) — sırayı döndürmek yerine tersine çevir
- [Sırala](node-sort) — ölçülen bir anahtara göre yeniden sırala
- [Listeler ve koleksiyonlar](lists-collections) — bir listenin tek bir kablo üzerinde nasıl ilerlediği
