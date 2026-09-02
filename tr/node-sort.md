<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Sırala

‹ Önceki: [Kaydır](node-shift) | Sonraki: [Yinelenenleri kaldır](node-dedupe) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-sort.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-sort.png" width="60" alt="Sırala düğüm simgesi">&nbsp;&nbsp;&nbsp;Sırala (düğüm)</h1>

*Öğeleri geometrik bir anahtara göre sırala.*

<p align="center"><a href="../images/tr/diagrams/node-sort.png"><img src="../images/tr/diagrams/node-sort.png" width="334" alt="Sırala düğüm şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Sırala

## Girişler

- **Geometri** (herhangi) — sıralanacak liste.
- **Ölçüt** (sayı, düzenlenebilir — varsayılan 0) — sıralama anahtarı: **0** Alan · **1** X · **2** Y · **3** Yarıçap (başlangıç noktasından mesafe) · **4** Açı (başlangıç noktası etrafında).
- **Azalan** (mantıksal) — sırayı ters çevirir, böylece anahtara göre en büyük / en son önce gelir.

## Çıkışlar

- **Geometri** (herhangi) — aynı öğeler, anahtara göre yeniden sıralanmış.

## Sırala ne işe yarar

Bir listeyi konuma göre değil, **ölçülen bir özelliğe** göre yeniden sıralar: alan, konum (X veya Y), başlangıç noktasından mesafe ya da onun etrafındaki açı. Anahtarın sayısını **Ölçüt**'e yazın; yönü tersine çevirmek için **Azalan**'ı açın.

**Açı**'ya göre sıralamak, dağınık bir nokta veya döşeme kümesini bir [Çokgen](node-polygon) veya [Yerleştir](node-place) düğümüne bağlamadan önce derli toplu bir döngü sırasına sokmanın hızlı yoludur — düzenli bir halka ile dolaşık bir yığın arasındaki fark budur. **Alan**'a göre sıralamak, aşağı akıştaki bir [Aralığı koru](node-keep-range) düğümünün, diyelim, en büyük üç yüzü kapmasını sağlar.

## İlgili

- [Ters çevir](node-reverse) · [Kaydır](node-shift) — diğer liste-sırası düğümleri
- [Alan](node-area) — Alan anahtarının arkasındaki ölçü
- [Aralığı koru](node-keep-range) — sıralamadan sonra en üstteki N tanesini al
- [Listeler ve koleksiyonlar](lists-collections) — bir listenin tek bir kablo üzerinde nasıl ilerlediği
