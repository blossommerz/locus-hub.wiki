<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Ok Stili

‹ Önceki: [Ölçü: Radyal](node-dimension-radial) | Sonraki: [Dönüştür](nodes-transform) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-arrow-style.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-arrow-style.png" width="60" alt="Ok Stili düğümü simgesi">&nbsp;&nbsp;&nbsp;Ok Stili (düğüm)</h1>

*İçinden geçen her şeye ok başı koyun — [Stil](node-style) düğümünün ölçü ikizi.*

<p align="center"><img src="../images/tr/diagrams/node-arrow-style.png" width="334" alt="Ok Stili düğümü şeması"></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Ok Stili

## Girişler

- **Geometri** (herhangi) — üzerine baş konacak şey. Bir **ölçünün** ok başı ayarlanır; **herhangi bir açık eğrinin** uç noktalarına baş **bindirilir**. Kapalı şekillerin (bölgeler, çemberler) ve noktaların uçları olmadığından, bunlar doğrudan geçer.
- **Baş** — baş stili: **Üçgen** (dolgulu), **Açık** (düz bir V) veya **Çentik** (mimari bir eğik çizgi). Bağlı bir tam sayı bunu indeksle geçersiz kılar.
- **Başlangıç** (mantıksal) / **Bitiş** (mantıksal) — her uçtaki başı açar veya kapatır.
- **Uzunluk** (sayı, düzenlenebilir) / **Genişlik** (sayı, düzenlenebilir) — baş boyutu, **milimetre** cinsinden. Ne ayarlarsanız o çizilir ve dışa aktarılır.

## Çıkışlar

- **Geometri** (herhangi) — başları ayarlanmış (bir ölçüde) ya da bindirilmiş (açık bir eğride) haliyle aynı geometri. Satır içi bir değiştiricidir — kaynak geometriyi asla değiştirmez.

## Nasıl çalışır

[Stil](node-style) gibi, Ok Stili de kabloda **satır içinde** durur. Bir ölçü için Ok Stili başı ölçünün üzerine damgalar, ölçünün kendi çizimi ve dışa aktarımı da buna uyar. Diğer her açık eğri için ise başı, ucun teğetine hizalı, uç noktada gerçek dolgulu bir kontur olarak bindirir — böylece dışa aktarılan oklar Illustrator, DXF ve lazer araçlarına giden yolculuğu sağ salim atlatır.

## İlgili

- [Stil](node-style) — bunun paralel olduğu kontur/dolgu ikizi.
- [Ölçü: Doğrusal](node-dimension-linear) · [Ölçü: Açı](node-dimension-angle) · [Ölçü: Radyal](node-dimension-radial) — baş taktığı ölçüler.
- [Ölçüler](dimensions) — ok başı stilleri ve sadık dışa aktarım.
