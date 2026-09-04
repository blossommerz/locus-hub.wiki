<!-- breadcrumb -->
[Ana Sayfa](Home) › Stil paletleri ve Yeniden mürekkeple

‹ Önceki: [Kaynak ve dikişler](weld-seams) | Sonraki: [Ölçüler](dimensions) ›

# Modelleme — Düzenleme

<!-- /breadcrumb -->

# Stil paletleri ve Yeniden mürekkeple

*Palet başına sekiz hazır kontur — kalem tonları, teknik kalem uçları, çizim standartları — Katmanlar panelinden seçilir ve tek adımda bütün bir çizime uygulanır.*

Çizdiğiniz her nesne bir **kontur** taşır: bir renk, bir genişlik ve isteğe bağlı bir kesik çizgi. Bunları elle ayarlamak yerine, Locus size **[Katmanlar paneli](layers-panel)** stil şeridinden mürekkeplediğiniz, adlandırılmış sekiz hazır kontur kümesi olan **stil paletleri** verir. Bir palet seçin, bir renk örneğine tıklayın ve seçili geometri o konturu alır.

## Kontur genişliği gerçek milimetredir

Bir konturun genişliği ekran pikseli değil, **milimetre** cinsinden ölçülür — bir çizimcinin uzandığı aynı ağırlıklar (ISO 128 serisi 0,13, 0,18, 0,25, 0,35, 0,50, 0,70, 1,00, 1,40 mm'yi kapsar). Genişlikler yakınlaştırmayla ölçeklenir, bu yüzden 0,13 mm'lik bir ince çizgi ile 1,4 mm'lik ağır bir çizgi, yakınlaştırdıkça gerçek ilişkilerini korur ve o gerçek boyutlarda dışa aktarılır.

## Renk örnekleri yarı saydam olabilir

Bir renk örneğinin rengi kendi opaklığını taşıyabilir — **Renkli Kalem** paletinin sekiz pigmenti hepsi kısmi opaklıkta mürekkeplenmiştir, bu yüzden düz değil yarı saydam okunurlar. %100'ün altında opaklığa sahip bir renk örneğiyle dolgulayın veya konturlayın, uygulandığı geometri, tıpkı bir Renk düğümünün Alfa'sı gibi, o miktar kadar saydam görünür.

## Sekiz palet

<p align="center"><a href="../images/tr/diagrams/style-palettes.png"><img src="../images/tr/diagrams/style-palettes.png" width="100%" alt="Bir ızgara olarak sekiz stil paleti — her palet kendi sekiz sıralı kontur yuvasının bir sırası (4H'den 6B'ye Grafit, Rapidograph ISO uçları, Renkli Kalem renk halkası, Sepya, ISO 128 kesik-çizgi-kodlu, Mavi Baskı, AutoCAD, Fusion), yuvalar her palette sütunlar halinde hizalanmış"></a></p>

Her palet, tek bir fikri paylaşan sekiz renk örneğidir. Yalnızca-kontur bir renk örneği, dolgusuna dokunmadan bir şekli yeniden mürekkepler.

*Sekiz çizim-mürekkebi kontur paleti. Bir şekli yeniden mürekkeplemek için bir renk örneği uygulayın; **Yeniden mürekkeple** her nesneyi yeni bir paletin aynı yuvasına eşler. Konturlar gerçek milimetre ağırlıklarında gösterilir, böylece genişlik rampaları ve kesik-çizgi-kodlu ISO / Mavi Baskı yuvaları gerçek okunur.*

- **Grafit** — kalem tonları 4H → 6B; kontur birlikte koyulaşır ve kalınlaşır. *(Koyu bir zeminde bu palet **Tebeşir** olur — aynı rampa soluk çalıştırılır.)*
- **Rapidograph** — tek siyah mürekkep, ISO 128 genişlik serisi boyunca sekiz uç.
- **Renkli Kalem** — tek bir ağırlıkta sekiz yarı saydam pigment, renk çemberi etrafında eşit aralıklı (OKLCh, sabit açıklık ve doygunluk) — hiyerarşi için değil, parçaları ayırt etmek için. Gri, Grafit'e aittir.
- **Sepya** — bistre ve demir-safra, elyazması kaydı, ince bir yıkamadan tam güç mürekkebe seyreltmeler olarak çalıştırılır.
- **ISO 128** — çizim standardı, **kesik çizgi deseninin anlamı taşıdığı** yer: görünür, gizli, merkez, hayalet, kesme düzlemi, ölçü, tarama.
- **Mavi Baskı** — siyanotip mavisi: kağıtta diazo tersine dönüşü, koyu zeminde baskının kendisi.
- **AutoCAD** — siyah üzerinde dizin renkleri (kırmızı / sarı / yeşil / camgöbeği / mavi / macenta / …), renk kodlu çizgi kalınlığıyla — plan değil, model uzayı.
- **Fusion** — renk olarak kısıtlama durumu: siyah çözülmüş, mavi hâlâ serbestlik taşıyor, turuncu yapı.

## Açık ve koyu ayrı setlerdir

Paletler **iki kez** yazılmıştır — biri açık bir zemin için, biri koyu bir zemin için — çünkü bir kontur zemin-bağımsız değildir: Grafit'in siyaha yakın 6B'si koyu bir tuvalde kaybolur, bu yüzden koyu biçimi (**Tebeşir**) aynı şeyi ifade etmek için rampayı ters yönde soluk konturlarla çalıştırır. Uygulamayı açık ve koyu arasında değiştirmek sizi aynı palette tutar — yuvalar iki set arasında eşleşir — ve renk örnekleri basitçe yeni zemin için kendini yeniden yazar.

## Bir stili uygulamak ve yeni geometrinin ne devraldığı

Mevcut seçimi mürekkeplemek için bir renk örneğine tıklayın. Stillenebilir **hiçbir şey** seçili değilken, seçtiğiniz renk örneği **yapışkan** olur — yeni geometri onu alır. Ama bir şey seçiliyken ve nesneleri bir stilde anlaşıyorken, yeni geometri **onu** devralır, böylece çizdiğiniz şey zaten orada olanla eşleşir. Seçimi temizlemek yapışkan renk örneğine döner.

## Stili Kopyala — damlalık

Bir nesneyi başka biri gibi göstermek için, **Stili Kopyala**'yı (damlalık — komut paletinden) kullanın. Önce değiştirmek istediğiniz nesneyi veya nesneleri seçin, Stili Kopyala'yı çalıştırın, sonra görünümünü istediğiniz nesneye tıklayın: bütün stili — **dolgu, kontur rengi, genişlik ve kesik çizgi** — seçimine tek adımda verilir. Kaynağın taşımadığı bir alan (diyelim ki dolgusu yok) hedeflerde bırakılmak yerine *temizlenir*, böylece sonuç gerçekten kaynakla eşleşir. Tek bir geri alma olarak iner ve **Esc** seçimi iptal eder.

## Yeniden mürekkeple — bütün bir çizimi yeniden stilleyin

**Yeniden mürekkeple**, bütün bir çizimi tek bir hamlede seçili palete taşır. Her nesnenin mevcut stili her paletin renk örnekleriyle eşleştirilir ve hedefin **aynı yuvasına** yeniden mürekkeplenir — Grafit'in *HB*'si Sepya'nın *orta*sı olur, ISO 128'in *gizli*si Mavi Baskı'nın *gizli*si olur, ve böyle devam eder. Tek bir geri alma adımıdır ve açık↔koyu geçişinin ötesine uzanır: her iki yazılmış seti de arar, böylece açık modda mürekkeplenmiş bir nesne koyuya geçtikten sonra da doğru yeniden mürekkeplenir.

Kesik çizgi de eşleştirilir: kesikli bir nesne asla düz bir renk örneğine çökmez (yoksa ISO 128'in *gizli*si *görünür ince* olarak okunurdu, ki bu yalnızca kesik çizgisiyle farklıdır) ve düz bir yuvaya mürekkeplemek, önceki yuvanın koyduğu kesik çizgiyi temizler.

> [!TIP]
> Paletler bir çizimin geometrisini değil, **nasıl** okunduğunu — mürekkebini — değiştirir. Yeniden mürekkeple, bir yapıyı hiçbir şeyi yeniden çizmeden kalem olarak, bir mavi baskı olarak veya ISO çizim kaydında görmenin en hızlı yoludur.

## İlgili

- [Katmanlar paneli](layers-panel) — stil şeridinin yaşadığı yer
- [Temalar](themes) — uygulamanın kendi arayüz renkleri, bu çizim mürekkeplerinden farklı bir şey
- [SVG dışa aktarma](export-svg) · [DXF dışa aktarma](export-dxf)
