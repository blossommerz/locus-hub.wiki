<!-- breadcrumb -->
[Ana Sayfa](Home) › Dönüştür

‹ Önceki: [Ok stili](node-arrow-style) | Sonraki: [Taşı](node-move) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-transform.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Dönüştür düğümleri</h1>

*Düğüm paletinin Dönüştür kategorisi.*

Bunları düğüm menüsündeki **Dönüştür**'den ekleyin. Her biri kendi sayfasına bağlanır.

<img src="../images/icons/node-move.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Taşı](node-move)** — geometriyi bir nereden→nereye vektörü boyunca adımlarla kopyalar (n kopya); Öteleme XY'nin geometri-vektör ikizi.

<img src="../images/icons/node-translate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Öteleme XY](node-translate-xy)** — geometriyi girilen bir X/Y kayması kadar adımlarla kopyalar (n kopya), her biri ayrı bir grup; Taşı'nın sayısal ikizi.

<img src="../images/icons/node-rotate.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Döndür](node-rotate)** — geometrinin bir merkez nokta etrafında n döndürülmüş kopyası; ya da her öğeyi görüntüye göre yerinde döndürmek için Açı'ya bir Değer alanı bağla (bir akış/yön alanı).

<img src="../images/icons/node-scale.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Ölçekle](node-scale)** — geometriyi bir merkez etrafında tekdüze bir çarpanla yeniden boyutlandırır (Merkez bağlı değilse kendi ağırlık merkezi); öğe başına görüntü güdümlü yarım tonlar için Ölçek'e bir Değer alanı bağla.

<img src="../images/icons/node-mirror.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Simetri](node-mirror)** — geometriyi Eksen başı → Eksen sonu boyunca bir eksen doğrusuna göre yansıtır; Orijinali koru, orijinali simetrinin yanında tutar.

<img src="../images/icons/node-offset.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Ofset](node-offset)** — geometriyi işaretli bir mesafe kadar öteler; köşe 0 Keskin/1 Yuvarlak/2 Pah/3 Yok.

<img src="../images/icons/node-fillet.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Yuvarlatma](node-fillet)** — köşeleri belirli bir yarıçaptaki teğet yaylarla yuvarlar (iki düz kenarın buluştuğu köşeler; yarıçap her köşeye sığması için otomatik sınırlanır).

<img src="../images/icons/node-chamfer.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Pah](node-chamfer)** — köşeleri düz kenarlarla eğimler (Yuvarlatma'nın düz kuzeni); Kenarlar = köşe başına pah parçaları (1 = düz bir pah, daha yüksek = pürüzlü bir yuvarlak).

<img src="../images/icons/node-array.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dizi](node-array)** — geometriyi Adet X × Adet Y ızgarasına Boşluk X / Y ile kopyalar.

<img src="../images/icons/node-array-directed.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Dizi: Yönlü](node-array-directed)** — iki temel vektör boyunca kafes dizisi; Vektör 1/2 bir doğru parçası (a→b) veya nokta ucu + Taban noktası (uç − taban) olarak; kesme / eğik / altıgen kafesler için; Düzelt (0/1/2) yatmasını önler.

<img src="../images/icons/node-place.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Yerleştir](node-place)** — bir geometrinin bir kopyasını bir listedeki her noktaya basar; Taban noktası her noktaya iner (bağlı değilse ağırlık merkezi).

<img src="../images/icons/node-placevariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[PlaceVariant](node-placevariant)** — bir Koleksiyon'un bir üyesini her siteye basar, Dizin'e göre seçilir (0 tabanlı, döngüsel).

<img src="../images/icons/node-rotatevariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[RotateVariant](node-rotatevariant)** — PlaceVariant'ın dönel ikizi: her sitede, her kopyası bir Koleksiyon'un bağımsız bir üyesi olan, Taban etrafında döndürülmüş dönel bir rozet basar.

<img src="../images/icons/node-mirrorvariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[MirrorVariant](node-mirrorvariant)** — PlaceVariant'ın yansıma ikizi: her sitede, orijinali ve yansıması her biri bir Koleksiyon'un bağımsız bir üyesi olan, bir Eksen'e göre (Eksen A→Eksen B) yansıtılmış bir çift.

<img src="../images/icons/node-rotatemirrorvariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[RotateMirrorVariant](node-rotatemirrorvariant)** — dihedral ikiz: her sitede, her kopyası bir Koleksiyon'un bağımsız bir üyesi olan yansıtılmış dönel bir rozet (kaleydoskop) — her dönme yuvası döşemeyi VE yansımasını alır.

<img src="../images/icons/node-polar-warp.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Kutupsal Büküm](node-polar-warp)** — bir geometrinin sınırlayıcı kutu alanını bir halkaya (iç/dış yarıçap) sarar; X'i açı olur (kenarlar +Y'de buluşur), Y'si yarıçap olur.
