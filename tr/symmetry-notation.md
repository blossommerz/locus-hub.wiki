<!-- breadcrumb -->
[Ana Sayfa](Home) › Simetri gösterimini okumak

‹ Önceki: [Altıgen kafes](hexagonal-lattice) | Sonraki: [Rastgele-döşeyici sistemi](random-tiler) ›

# Desenler ve Simetri

<!-- /breadcrumb -->

# Simetri gösterimini okumak

[17 duvar kağıdı grubunun](wallpaper-groups) her biri kısa bir kod taşır — `p1`, `cmm`, `p4m`, `p6m` — ve bu kodlar rastgele değildir. Bunlar, kristalografların iki boyutlu simetri grupları için kullandığı standart kısaltma olan **uluslararası (Hermann–Mauguin) gösterim**dir ve Locus'un cluster ön ayarlarına ve her grubun diyagramının gösterim yarısına koyduğu aynı etiketlerdir. Kodu okumayı öğrendiğinde, isim tek başına bir desenin hangi aynalara, kaymalara ve dönmelere sahip olduğunu söyler.

## Sembolün kodladığı şey

Bir duvar kağıdı grubu sembolü soldan sağa kısa bir tarif olarak okunur:

1. **Kafes harfi — `p` veya `c`.** `p` bir *ilkel* hücredir: tekrarlayan paralelkenar yalnızca köşelerinde kafes noktaları taşır. `c` bir *merkezlenmiş* hücredir: ortada fazladan bir kafes noktası oturur, bir eşkenar dörtgen desenin bir dikdörtgen üzerinde daha temiz tarif edildiği zaman kullanılır. On yedinin yalnızca ikisi merkezlenmiştir — `cm` ve `cmm`.
2. **Dönme derecesi — `1`, `2`, `3`, `4` veya `6`.** Desendeki en yüksek dönel simetri derecesi. `1` hiçbirini (yalnızca ötelemeler) ifade eder; `2` bir yarım dönüş, `4` bir çeyrek dönüş, ve böyle devam eder. *Kristalografik kısıtlama*, 5-katlı ve 7-katlının asla görünmemesinin nedenidir — böyle bir dönme düzlemi periyodik olarak döşeyemez.
3. **Yön sembolleri — `m`, `g` veya `1`.** Kalan her konum, belirli bir kafes yönü boyunca ne olduğunu tarif eder: `m` bir **ayna** (yansıma) ekseni, `g` bir **kayma** (yansıt-ve-kaydır) ekseni, `1` o yönde hiçbir şey.

Yani sembol sırayla hücre türünü, en güçlü dönmeyi, sonra yön yön yansımaları ve kaymaları adlandırır.

## Bir sembolü konum konum okumak

- **`p4m`** — ilkel hücre, 4-katlı dönme, ayna doğruları. Tam form `p4mm`, aynaların *iki* farklı yönde çalıştığını yazar: 4-katlı merkezler boyunca ve aralarında çapraz olarak.
- **`pmg`** — ilkel, 2-katlı, bir yönde bir **m**irror (ayna) ve dik yönde bir **g**lide (kayma) ile. Tam form `p2mg`.
- **`pgg`** — ilkel, 2-katlı, her iki yönde de **g**lide'lar ve hiç ayna yok. Tam form `p2gg`.
- **`p3m1` ile `p31m`** — ikisi de 3-katlı dönme ve aynalarla ilkeldir, ama `m` ve `1`'in *konumu* o aynaların kafese göre nerede oturduğunu kaydeder. `p3m1`'de her 3-katlı merkez bir ayna doğrusunun **üzerinde** oturur; `p31m`'de aynalar hücre kenarları boyunca çalışır ve bazı 3-katlı merkezler onların **dışında** oturur. Aynı bileşenler, farklı düzenleme — ve gösterim, isimlerini birbirinden ayıran tek kısımdır.

Bu son çift, yön *konumlarının* neden önemli olduğunun tam nedeni: `m1` ve `1m` aynı grup değildir.

## Kısa form ile tam form

Duvar kağıdı grupları sayfasındaki kodlar **kısa** formdur — günlük isimler. Her birinin ayrıca her konumu açıkça yazan bir **tam** formu vardır:

| Kısa | Tam | Kısa | Tam |
|---|---|---|---|
| `p1` | `p1` | `cmm` | `c2mm` |
| `p2` | `p211` | `p4` | `p4` |
| `pm` | `p1m1` | `p4m` | `p4mm` |
| `pg` | `p1g1` | `p4g` | `p4gm` |
| `cm` | `c1m1` | `p3` | `p3` |
| `pmm` | `p2mm` | `p3m1` | `p3m1` |
| `pmg` | `p2mg` | `p31m` | `p31m` |
| `pgg` | `p2gg` | `p6` | `p6` |
| | | `p6m` | `p6mm` |

Kısa form, hiçbir belirsizlik kalmadığı sürece çıkarılabilecek `1`'leri ve `m`'leri basitçe düşürür — `p1m1`, `pm`'ye, `p2mm` `pmm`'ye çöker. `p3m1` ve `p31m`, `1`'lerini tam olarak onları birbirinden ayıran şey olduğu için korur.

## Ana çizelge

Kesin tek sayfalık referans, Doris Schattschneider'ın 1978 makalesi *The Plane Symmetry Groups: Their Recognition and Notation*'dan **Chart 2**'dir. 17 kafes hücresinin tümünü simetri öğeleriyle çizer ve her biri için hem kısa hem tam uluslararası gösterimi verir — Locus gösterim diyagramlarının izlediği kaynak.

<a href="https://raw.githubusercontent.com/wiki/blossommerz/locus-hub/files/schattschneider-1978-plane-symmetry-groups.pdf"><img src="../images/symmetry-notation/schattschneider-chart2-p442.png" width="100%" alt="Schattschneider Chart 2 — 17 düzlem simetri grubu, her biri ayna eksenleri (çift çizgiler), kayma eksenleri (kesikli), dönme merkezleri (elmas 2-katlı, üçgen 3-katlı, kare 4-katlı, altıgen 6-katlı) ile bir kafes hücresi olarak çizilmiş ve parantez içinde tam gösterimle kısa formda uluslararası gösterim verilmiş"></a>

*Schattschneider (1978), s. 442'den Chart 2. **Tam makaleyi (PDF) indirmek için çizelgeye tıkla.** Referans için yeniden üretildi.*

Çizelgeyi okumak: çift çizgiler ayna (yansıma) eksenleridir, kesikli çizgiler kayma eksenleridir ve küçük açık şekiller dönme merkezlerini işaretler — elmas = 2-katlı, üçgen = 3-katlı, kare = 4-katlı, altıgen = 6-katlı. `cm` ve `cmm` üzerindeki noktalı dış hat "merkezlenmiş hücre"yi işaretler. Bunlar, Locus'un her grubun **Kılavuzlar** çıkışında çizdiği aynı kurallardır.

## Bu makale neden

Schattschneider'dan önce, uluslararası (Hermann–Mauguin) gösterim çoğunlukla, üç boyutlu kristalleri tarif etmek üzere büyümüş ve düz, iki boyutlu desenlere uygulaması zahmetli olan kristalografi literatüründe yaşıyordu. Onun makalesi, onu bir standart referans yapan iki şey yaptı — hâlâ *The American Mathematical Monthly*'den MathWorld'e kadar alanın kaynakçalarında çıkıyor:

- Tüm 17 grup için **tam ve kısa uluslararası sembolleri tek bir net çizelgede yan yana yerleştirdi**, o zamanki rakip gösterimleri uzlaştırdı ve matematikçilerin, döşeme teorisyenlerinin ve tasarımcıların o zamandan beri kullandığı isimleri — duvar kağıdı grupları sayfasındaki tam o kodları — yerleştirdi.
- **Pratik bir tanıma yöntemi** verdi: verilen bir periyodik desenin 17 grubun hangisine ait olduğunu, en yüksek dönmesinin ne olduğunu, yansımaları olup olmadığını ve kaymaları olup olmadığını sorarak belirlemenin adım adım bir yolu. Sonraki sayısız metinde (ve bugün Wikipedia'da) yeniden üretilen karar-tablosu yaklaşımı buradan geliyor.

Bu kombinasyon — okuyabileceğin bir gösterim ve takip edebileceğin bir yöntem — duvar kağıdı simetrisini analiz ederken bu makalenin neden önemli olduğudur: "on yediden hangisi bu?" sorusunu bir uzman yargısından herkesin çözüp belirsizlik olmadan adlandırabileceği bir şeye dönüştürür.

> **Alıntı.** Doris Schattschneider, "The Plane Symmetry Groups: Their Recognition and Notation," *The American Mathematical Monthly* **85**, no. 6 (Haziran–Temmuz 1978): 439–450.

## Locus'ta gördüğünle nasıl eşleşir

Her grubun **Kılavuzlar** çıkışı — [duvar kağıdı grupları](wallpaper-groups) sayfasındaki gösterim görünümü — tam olarak bu öğeleri çizer: çift çizgiler olarak ayna doğruları, kesikli kayma doğruları ve altıgen / kare / üçgen / elmas glifleri olarak dönme merkezleri. Kod, çizelge ve tuval üzerindeki kılavuzların hepsi aynı simetriyi üç şekilde tarif eder.

## İlgili

- [17 duvar kağıdı grubu](wallpaper-groups) — döşemesi, cluster düğümü ve gösterim diyagramıyla bir cluster ön ayarı olarak her grup.
