<!-- breadcrumb -->
[Ana Sayfa](Home) › [Görüntü ve Alanlar](nodes-image-fields) › Eğri Eşleyici

‹ Önceki: [Görüntü Örnekleme](node-image-sample) | Sonraki: [Birleştir](nodes-combine) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-graph-mapper.png" width="60" alt="Eğri Eşleyici düğümü simgesi">&nbsp;&nbsp;&nbsp;Eğri Eşleyici (düğüm)</h1>

*Bir değeri (ya da bir alanı) düzenlenebilir bir Photoshop-Eğrileri tarzı eğriden yeniden eşle; düğümdeki noktaları sürükle, Çıkış Min/Maks'a ölçekle.*

<p align="center"><a href="../images/tr/diagrams/node-graph-mapper-effect.png"><img src="../images/tr/diagrams/node-graph-mapper-effect.png" width="360" alt="Bir grafik kutusunda yeniden eşleme eğrisi: giriş ekseni 0'dan 1'e uzanır, çıkış ekseni Çıkış Min'den Çıkış Maks'a; bir S-eğrisi üzerinde sürüklenebilir kontrol noktalarıyla."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-graph-mapper.png"><img src="../images/tr/diagrams/node-graph-mapper.png" width="334" alt="Eğri Eşleyici düğümü şeması"></a></p>

**Kategori:** [Görüntü ve Alanlar](nodes-image-fields) · **Ekle menüsü:** Görüntü ve Alanlar ▸ Eğri Eşleyici


## Girişler

- **Giriş** (herhangi) — eğri boyunca yeniden eşlenecek sayı ya da alan.
- **Çıkış Min** (sayı) — çıkış aralığının alt ucu.
- **Çıkış Maks** (sayı) — çıkış aralığının üst ucu.
- **Önizleme** (açık/kapalı) — yerinde eğri önizlemesini açar/kapatır.

## Çıkışlar

- **Çıkış** (herhangi) — yeniden eşlenmiş değer ya da alan.

## Giriş girişi — bir değer mi, bir alan mı

**Giriş**, *herhangi* türündedir:

- **Tek bir sayı** — eğri boyunca yeniden eşlenir ve tek bir sayı olarak döndürülür (Çıkış Min / Maks'a ölçeklenmiş).
- **Bir değer alanı** — eğri alana bileşik olarak uygulanır, böylece görüntü güdümlü koca bir alan yeniden eşlenmiş olarak çıkar, Çember'in Yarıçapı veya Döndür'ün Açısı gibi alan-duyarlı bir giriş için hazır.

## İlgili

- [Görüntü Örnekleme](node-image-sample) — bunun yeniden eşlediği görüntü alanı · [Rastgele](node-random) — başka bir değer-alanı kaynağı.
- [Alana duyarlı düğümler](field-nodes) — hangi girişlerin bir alan okuyabildiği · [Yarım ton hattı](pipeline)
