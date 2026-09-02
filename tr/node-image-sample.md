<!-- breadcrumb -->
[Ana Sayfa](Home) › [Görüntü ve Alanlar](nodes-image-fields) › Görüntü Örnekleme

‹ Önceki: [Görüntü](node-image) | Sonraki: [Eğri Eşleyici](node-graph-mapper) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-image-sample.png" width="60" alt="Görüntü Örnekleme düğümü simgesi">&nbsp;&nbsp;&nbsp;Görüntü Örnekleme (düğüm)</h1>

*Bir görüntüyü, diğer düğümleri yönlendirmek için değerlerden oluşan bir ALANA dönüştür (parlaklık/R/G/B/alfa); kanalı ve sarmayı (döşe/yansıt/uzat) ayarlamak için haplara tıkla.*

<p align="center"><a href="../images/tr/diagrams/node-image-sample-effect.png"><img src="../images/tr/diagrams/node-image-sample-effect.png" width="500" alt="Solda bir gradyan görüntü, sağda örneklenen parlaklığa göre boyutlanmış noktalardan oluşan bir alana dönüştürülmüş."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-image-sample.png"><img src="../images/tr/diagrams/node-image-sample.png" width="334" alt="Görüntü Örnekleme düğümü şeması"></a></p>

**Kategori:** [Görüntü ve Alanlar](nodes-image-fields) · **Ekle menüsü:** Görüntü ve Alanlar ▸ Görüntü Örnekleme


## Girişler

- **Görüntü** (herhangi) — uzay boyunca örneklenecek görüntü.
- **Kanal** (açılır liste) — hangi kanalın okunacağı: **Parlaklık** (varsayılan), **Kırmızı**, **Yeşil**, **Mavi** ya da **Alfa**. Bağlı değilken açılır liste olarak gösterilir; onu yönlendirmek için bir 0–4 tam sayısı kabla.
- **Sarma** (açılır liste) — alanın görüntünün kenarlarının dışında nasıl okunacağı: **Uzat** (kenarı sabitle, varsayılan), **Döşe** (tekrarla) ya da **Yansıt**.

## Çıkışlar

- **Alan** (herhangi) — örneklenen kanal, bir konum-değer alanı olarak.

## İlgili

- [Görüntü](node-image) — bunun örneklediği resmi yerleştir · [Eğri Eşleyici](node-graph-mapper) — alanı bir eğri boyunca yeniden eşle · [Rastgele](node-random) — bir görüntü yerine rastgele bir çekilişten değer alanı.
- [Alana duyarlı düğümler](field-nodes) — hangi girişlerin bir alan okuyabildiği · [Yarım ton hattı](pipeline)
