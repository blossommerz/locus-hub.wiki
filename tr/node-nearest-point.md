<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › En Yakın Nokta

‹ Önceki: [Elips Üzerinde Nokta](node-point-on-ellipse) | Sonraki: [Dik Ofset](node-perpendicular-offset) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-nearest-point.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-nearest-point.png" width="60" alt="En Yakın Nokta düğümü simgesi">&nbsp;&nbsp;&nbsp;En Yakın Nokta (düğüm)</h1>

*Bir kümedeki, bir hedef konuma en yakın duran tek nokta.*

<p align="center"><img src="../images/tr/diagrams/node-nearest-point.png" width="334" alt="En Yakın Nokta düğümü şeması"></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ En Yakın Nokta

## Girişler

- **Noktalar** (nokta) — seçilecek bir nokta kümesi.
- **X** (sayı, düzenlenebilir) / **Y** (sayı, düzenlenebilir) — hedef konum.

## Çıkışlar

- **Nokta** (nokta) — kümedeki (X, Y)'ye en yakın tek nokta. Küme boşsa boş.

## Ne işe yarar

Bir düğümden birkaç nokta çıktığında, En Yakın Nokta, *nerede* olması gerektiğini işaret ederek gerçekten kastettiğinizi seçer. Asıl kullanımı bir kesişimi belirsizlikten kurtarmaktır: [Kesişim Noktaları](node-intersection-points), iki nesnenin kesiştiği **her** yeri döndürür ve bir hedef konum, istediğiniz tek kesişimi seçer — modelleme görünümünün bir kesişimin hangi kesişmeyi seçtiğini hatırlamasıyla aynı şekilde.

## İlgili

- [Kesişim Noktaları](node-intersection-points) — kümenin genelde kaynağı.
- [Düğümlere Dönüştür](convert-to-nodes), bir yapının seçtiği kesişimi yeniden üretmek için bunu kullanır: hedef, orijinalin sakladığı tohumdur, böylece yeniden inşa edilen nokta aynı kesişime iner.
