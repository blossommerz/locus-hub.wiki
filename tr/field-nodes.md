<!-- breadcrumb -->
[Ana Sayfa](Home) › Alana duyarlı düğümler

‹ Önceki: [Yarım ton hattı](pipeline) | Sonraki: [.locus dosyası](locus-format) ›

# Görüntü Güdümlü Alanlar

<!-- /breadcrumb -->

# Alana duyarlı düğümler

*Hangi düğüm girişleri bir değer alanı kabul eder, böylece bir görüntü onları öğe başına yönlendirebilir.*

<p align="center"><a href="../images/tr/diagrams/field-nodes-effects.png"><img src="../images/tr/diagrams/field-nodes-effects.png" width="100%" alt="Altı panel, her birinde farklı bir alana duyarlı düğümü yönlendiren aynı radyal görüntü alanı: Ölçek (parlaklığa göre boyutlanan kareler), Çember yarıçapı (çemberler), Döndür (döndürülmüş kareler), Dikdörtgen genişliği (genişleyen çubuklar), Ofset (iç içe dış hatlar) ve Döndür ve Ölçekle (hem büyüyen hem dönen işaretler) — parlak merkeze doğru büyüyor, karanlık kenarlarda hiçe iniyor"></a></p>

Bir **değer alanı**, uzayda değişen bir sayıdır (bkz.
[Yarım ton hattı](pipeline)). Belirli düğüm girişleri, tek bir sayı yerine bir alan
kabul eder — bunu yaptıklarında, düğüm alanı **öğe başına bir kez** örnekler,
böylece bir listedeki her şekil, konumuna göre kendi değerini alır.

*Bir görüntü, altı sonuç — her panelde farklı bir düğüme bağlanan aynı alan. Her şekil alanı kendi konumunda örnekler, bu yüzden etki parlak merkeze doğru şişer ve karanlık kenarlarda söner.*

## Bir alan okuyan girişler

- **Ölçek** — öğe başına çarpan (her öğenin ağırlık merkezi civarında). Kanonik yarım ton
  yönlendiricisi.
- **Ofset** — öğe başına ofset mesafesi.
- **Çember** — öğe başına yarıçap.
- **Döndür** — öğe başına açı (derece cinsinden).
- **Dikdörtgen** — öğe başına yönlü genişlik.
- **Yerleştir** — her damgaya uygulanan döndürme ve ölçek, her hedef noktada örneklenir.

## Nasıl anlarım

Bir sayısal giriş bir alan kabul ediyorsa, ona bir alan bağlamak "olduğu gibi çalışır" —
değer tekdüze yerine öğe başına olur. Bunun yerine düz bir sayı bağla, giriş normal
davranır (her yerde aynı değer).

> [!CAUTION]
> **Liste büyüyor**
> Zamanla daha fazla giriş alana duyarlı hale geliyor (yuvarlatma/pah yarıçapı, dizi
> boşluğu ve başkaları tartışıldı). Bu sayfayı sonlandırırken güncel kümeyi yapıya
> karşı doğrula.
