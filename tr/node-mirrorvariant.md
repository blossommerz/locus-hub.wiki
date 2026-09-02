<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › MirrorVariant

‹ Önceki: [RotateVariant](node-rotatevariant) | Sonraki: [RotateMirrorVariant](node-rotatemirrorvariant) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-mirrorvariant.png" width="60" alt="MirrorVariant düğümü simgesi">&nbsp;&nbsp;&nbsp;MirrorVariant (düğüm)</h1>

*PlaceVariant'ın yansıma ikizi: her sitede, orijinali ve yansıması her biri bir Koleksiyon'un bağımsız bir üyesi olan, bir Eksen'e göre (Eksen A→Eksen B) yansıtılmış bir çift.*

<p align="center"><a href="../images/tr/diagrams/node-mirrorvariant.png"><img src="../images/tr/diagrams/node-mirrorvariant.png" width="334" alt="MirrorVariant düğümü şeması"></a></p>

Kopya başına yeni bir çekiliş için Dizin'e bir Rastgele Nokta-başına alanı bağla; Orijinali koru, yansıtılmamış orijinali tutar. Saf yansıma gruplarını kapsar (pm/pg/cm)

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ MirrorVariant


## Girişler

- **Koleksiyon** (herhangi) — seçilecek üye kümesi.
- **Noktalar** (nokta) — hedef siteler; her birine yansıtılmış bir çift iner.
- **Taban noktası** (nokta) — her üyenin sitenin üzerine inen noktası; varsayılan olarak ağırlık merkezidir.
- **Eksen A** (nokta) — yansıma eksenini tanımlayan birinci nokta; tabandan geçir.
- **Eksen B** (nokta) — yansıma eksenini tanımlayan ikinci nokta.
- **Orijinali koru** (açık/kapalı) — yansımayla birlikte yansıtılmamış orijinali de tutar.
- **Dizin** (herhangi) — her kopyanın hangi üyeyi çekeceği (0 tabanlı, döngüsel); bir sayı, kopya başına bir alan ya da bir **liste** (kopya başına bir dizin).

## Çıkışlar

- **Geometri** (herhangi) — yansıtılmış çiftler bir liste olarak, her kopya kendi grubunda.

## Dizin girişi — tek bir üye ya da kopya başına bir çekiliş

**Dizin** (tipi *herhangi*), yansıtılmış çiftin her iki üyesi için **Koleksiyon**'un hangi üyesinin kullanılacağını seçer:

- **Bir sayı** — ikisi de o tek üyeyi kullanır (0 tabanlı, döngüsel).
- **Bir Rastgele "Nokta-başına" alanı** — her kopya kendi üyesini bağımsız olarak çeker.

## İlgili

- [Simetri](node-mirror) — tek şekilli sürüm · [PlaceVariant](node-placevariant) · [RotateVariant](node-rotatevariant) · [RotateMirrorVariant](node-rotatemirrorvariant) — aynı fikrin yerleştirilmiş, döndürülmüş ya da ikisi birden hali.
- [Topla](node-collect) — Koleksiyon'u oluştur · [Rastgele](node-random) — **Dizin** üzerinden kopya başına farklı bir üye · [Listeler ve koleksiyonlar](lists-collections)
