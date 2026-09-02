<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Dik Ofset

‹ Önceki: [En Yakın Nokta](node-nearest-point) | Sonraki: [İşaret](node-tick) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-perpendicular-offset.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-perpendicular-offset.png" width="60" alt="Dik Ofset düğümü simgesi">&nbsp;&nbsp;&nbsp;Dik Ofset (düğüm)</h1>

*Bir kenardan dik açıyla itilmiş bir nokta — bir taban noktasından, a→b doğrusuna dik olarak, bir mesafe kadar.*

<p align="center"><img src="../images/tr/diagrams/node-perpendicular-offset.png" width="334" alt="Dik Ofset düğümü şeması"></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Dik Ofset

## Girişler

- **Nereden** (nokta) — ofsetin başladığı taban nokta.
- **Kenar Başı** (nokta) / **Kenar Sonu** (nokta) — ofsetin *yönünü* dikliği belirleyen a→b **kenarı**.
- **Tutamaç** (nokta) — isteğe bağlı. Kablolandığında, ofset mesafesi bu tutamacın a→b doğrusuna kendi dik uzaklığıdır — sürükleyerek genişliği ayarlayabilmeniz için sürüklenebilir genişlik-tutamacı durumu.
- **Mesafe** (sayı, düzenlenebilir) — hiçbir Tutamaç kablolu değilken ofset mesafesi.
- **Kenar Uzunluğu** (mantıksal) — açıkken, mesafe a→b'nin canlı uzunluğunu takip eder (böylece bir kare, siz onu yeniden boyutlandırırken kare kalır); yalnızca Mesafe'nin **işareti** hangi tarafı seçer.

## Çıkışlar

- **Nokta** (nokta) — `Nereden` artı a→b'nin birim dikinin mesafeyle çarpımı.

## Mesafe nasıl belirlenir

Nokta `Nereden + dikBirim(a→b) · d`'dir. `d` mesafesi, sırasıyla:

1. bir Tutamaç kablolanmışsa **Tutamacın** a→b doğrusuna işaretli dik uzaklığı;
2. yoksa, **Kenar Uzunluğu** açıkken, a→b'nin işaretli uzunluğu (işareti Mesafe'den alınır);
3. yoksa doğrudan **Mesafe**.

## İlgili

- **Modelleme görünümünde:** yönlü bir [Dikdörtgen (yönlü)](draw-rect-directed)'in ve bir [Kare](draw-square)'nin uzak köşeleri taban kenardan dik ofsetlerdir — bu düğüm onların ikizidir.
- [Düğümlere Dönüştür](convert-to-nodes), yönlü bir dikdörtgen ya da kare köşesi için bunu yayar. Orada Mesafe sabit bir değer olarak kalır, bir kaydırıcı değil — bir köşenin genişliği dikdörtgenin genişliğidir, serbest bir değişken değil.
