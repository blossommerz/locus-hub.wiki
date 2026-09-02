<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Alana Göre Koru

‹ Önceki: [Türe Göre Ayır](node-separate-by-type) | Sonraki: [Her N'inciyi Koru](node-filter-by-index) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1>Alana Göre Koru (düğüm)</h1>
<!-- icon pending: ../images/icons/node-filter-by-area.png — Blossom to design + upload -->

*Kapalı bölgeleri alanlarına göre koru ya da reddet. Noktalar ve açık eğriler her zaman Korunanlar'a geçer.*

<p align="center"><a href="../images/tr/diagrams/node-filter-by-area-effect.png"><img src="../images/tr/diagrams/node-filter-by-area-effect.png" width="500" alt="Dört farklı boyutta bölge; iki orta boy olanı vurgu renginde korunuyor, çok küçük ve çok büyük olanlar grileştirilmiş."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-filter-by-area.png"><img src="../images/tr/diagrams/node-filter-by-area.png" width="334" alt="Alana Göre Koru düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Alana Göre Koru


Her kapalı bölgeyi alanına göre **Korunanlar**'a ya da **Reddedilenler**'e yönlendirir. İnce kıymıkları düşürmek için bir **Min** ayarla, büyük parçaları düşürmek için bir **Maks** ayarla, ya da bir bant tutmak için ikisini birden. **Maks Alan 0**, üst sınır yok anlamına gelir. Serbest noktalar ve açık eğriler alan değildir, bu yüzden her zaman Korunanlar'a düşer.

Min ve Maks, düğüm yüzünde satır içinde düzenlenebilir — çift tıkla ve yaz, kablo gerekmez.

## Girişler

- **Geometri** (herhangi) — bölge alanına göre filtrelenecek geometri.
- **Min Alan** (sayı, düzenlenebilir — varsayılan 0) — korunacak en küçük alan, **mm²** cinsinden.
- **Maks Alan** (sayı, düzenlenebilir — varsayılan 0; 0 = üst sınır yok) — korunacak en büyük alan, **mm²** cinsinden.

## Çıkışlar

- **Korunanlar** (herhangi) — aralıktaki bölgeler, artı tüm noktalar ve açık eğriler
- **Reddedilenler** (bölge) — aralık dışındaki bölgeler
