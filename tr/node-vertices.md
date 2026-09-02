<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Köşeler

‹ Önceki: [Dikdörtgeni / Çokgeni Ayrıştır](node-explode-polygon) | Sonraki: [Kontrol Noktaları](node-control-points) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-vertices.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-vertices.png" width="60" alt="Köşeler düğümü simgesi">&nbsp;&nbsp;&nbsp;Köşeler (düğüm)</h1>

*Bir bölge veya eğrinin köşe noktaları, noktalar olarak.*

<p align="center"><a href="../images/tr/diagrams/node-vertices-effect.png"><img src="../images/tr/diagrams/node-vertices-effect.png" width="520" alt="Beş köşesinin her birinde bir nokta işaretlenmiş bir beşgen; her köşenin bir nokta olduğunu belirten bir açıklama notu."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-vertices.png"><img src="../images/tr/diagrams/node-vertices.png" width="334" alt="Köşeler düğümü diyagramı"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Köşeler

## Girişler

- **Geometry** (herhangi) — köşelerini istediğiniz bölge veya eğri.

## Çıkışlar

- **Points** (nokta) — her kontur köşesinde (vertex) bir nokta, bir liste olarak.

## Köşeler ne için

Köşeler, beslediğiniz her şeyin köşe noktalarını çeker. Öncelikle bir **inceleme** aracıdır: onu **Numbers** açık bir [Önizleme](node-preview)'ye bağlayın ve bir yapıyı geri okuyabilirsiniz — köşelerini sayın, ya da [Yuvarlatma](node-fillet) veya bir mantıksalı bozan türden, üst üste oturan **çakışan/yinelenen köşeleri** tespit edin. (Onları bulduğunuzda, [Köşeleri Kaynakla](node-weld-vertices) çözümdür.)

Bir şeklin köşelerini eğri tutamaçlarından ayırt etmek için [Kontrol Noktaları](node-control-points)'ndan farklı renklendirin.

## İlgili

- [Kontrol Noktaları](node-control-points) — Bézier tutamaçları, köşelerin eşlikçisi
- [Köşeleri Kaynakla](node-weld-vertices) — Köşeler'in bulmanıza yardım ettiği yinelenen köşeleri birleştirin
- [Önizleme](node-preview) — noktaları incelemek için Numbers'ı açın
