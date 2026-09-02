<!-- breadcrumb -->
[Ana Sayfa](Home) › [Dönüştür](nodes-transform) › RotateMirrorVariant

‹ Önceki: [MirrorVariant](node-mirrorvariant) | Sonraki: [Kutupsal Büküm](node-polar-warp) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotatemirrorvariant.png" width="60" alt="RotateMirrorVariant düğüm simgesi">&nbsp;&nbsp;&nbsp;RotateMirrorVariant (düğüm)</h1>

*Dihedral ikiz: her sitede, her kopyası bir Koleksiyon'un bağımsız bir üyesi olan yansıtılmış dönel bir rozet (kaleydoskop) — her dönme yuvası döşemeyi VE yansımasını alır.*

<p align="center"><a href="../images/tr/diagrams/node-rotatemirrorvariant.png"><img src="../images/tr/diagrams/node-rotatemirrorvariant.png" width="334" alt="RotateMirrorVariant düğüm şeması"></a></p>

Kopya başına yeni bir çekiliş için Dizin'e bir Rastgele Nokta-başına alanı bağlayın. Tekrar 1/2/3/5, D2/D3/D4/D6 gruplarını verir (pmm…cmm / p3m / p4m / p6m)

**Kategori:** [Dönüştür](nodes-transform) · **Ekle menüsü:** Dönüştür ▸ RotateMirrorVariant


## Girişler

- **Koleksiyon** (herhangi) — seçilecek üyeler kümesi.
- **Noktalar** (nokta) — siteler; her birine yansıtılmış bir rozet basılır.
- **Taban noktası** (nokta) — her üyenin yansıdığı, etrafında döndüğü ve üzerine indiği nokta; bağlı değilse ağırlık merkezine varsayılır.
- **Açı°** (herhangi) — dönme yuvası başına derece; k. kopya k × Açı°'de oturur (pozitif saat yönünde döner).
- **Tekrar** (sayı) — rozet başına dönme yuvası; 1/2/3/5, D2/D3/D4/D6 verir.
- **Orijinali koru** (açık/kapalı) — 0'daki döndürülmemiş yuvayı da dahil eder.
- **Eksen A** (nokta) — yansıma eksenini tanımlayan ilk nokta; tabanda tut.
- **Eksen B** (nokta) — yansıma eksenini tanımlayan ikinci nokta.
- **Dizin** (herhangi) — her kopyanın hangi üyeyi çektiği (0 tabanlı, döngüsel); bir sayı, kopya başına bir alan ya da bir **liste** (kopya başına bir dizin).

## Çıkışlar

- **Geometri** (herhangi) — yansıtılmış-rozet kopyaları bir liste olarak, her biri kendi grubunda.

## Dizin girişi — tek bir üye mi, kopya başına bir çekiliş mi

**Dizin** (*herhangi* türünde) kaleydoskopik rozetin her kopyasında **Koleksiyon**'ın hangi üyesinin kullanılacağını seçer:

- **Bir sayı** — her kopya o tek üyeyi kullanır (0 tabanlı, döngüsel).
- **Bir Rastgele "Nokta-başına" alanı** — her kopya kendi üyesini bağımsız olarak çeker.

## İlgili

- [PlaceVariant](node-placevariant) · [RotateVariant](node-rotatevariant) · [MirrorVariant](node-mirrorvariant) — daha basit varyantlar; bu düğüm döndürme ve yansımayı dihedral bir rozette birleştirir.
- [Topla](node-collect) — Koleksiyon'u oluştur · [Rastgele](node-random) — **Dizin** üzerinden kopya başına farklı bir üye · [Listeler ve koleksiyonlar](lists-collections)
