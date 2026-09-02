<!-- breadcrumb -->
[Ana Sayfa](Home) › Soketler ve kablolar

‹ Önceki: [Düğüm grafiği nasıl çalışır](overview) | Sonraki: [Düğüm ekleme ve bağlama](adding-nodes) ›

# Düğümler Penceresi

<!-- /breadcrumb -->

# Soketler ve kablolar

*Düğüm grafiğinin veri tiplerini nasıl kodladığı — soket renkleri ve şekilleri, ve bir kablonun rengi ile kalınlığının size ne söylediği.*

Düğüm grafiğindeki her bağlantı **tipli** veri taşır ve Locus o tipi soketin ve kablosunun *görünüşüne* kodlar. Renkleri ve şekilleri okuyabildiğinizde, herhangi bir kablonun ne taşıdığını hiçbir şeye tıklamadan izleyebilirsiniz.

## Soket tipleri — renk ve şekil

<p align="center"><a href="../images/tr/diagrams/socket-types-legend.png"><img src="../images/tr/diagrams/socket-types-legend.png" width="640" alt="On soket tipi, her biri kendi şekli ve rengiyle gösterilmiş"></a></p>

Her veri tipinin kendi **rengi** ve kendi **şekli** vardır, böylece tipleri bir bakışta bile ayırt edebilirsiniz (renk ayırt etmesi zor olsa bile). Bir **kablo taşıdığı tipin renginde çizilir**, böylece her iki uç ve aralarındaki çizgi eşleşir.

| Tip | Renk | Şekil | Ne taşır |
|---|---|---|---|
| **Sayı** | `#cc5de8` üzüm | açık halka | düz bir değer |
| **Nokta** | `#4dabf7` mavi | dolu daire | bir konum |
| **Eğri** | `#40c057` yeşil | üçgen | bir doğru veya dış hat |
| **Bölge** | `#ff922b` turuncu | dolu kare | dolu bir alan |
| **Mantıksal** | `#f06595` pembe | sağa bakan üçgen | bir açık/kapalı bayrağı |
| **Renk** | `#fcc419` sarı | dolu altıgen | bir RGBA rengi |
| **Görüntü** | `#22b8cf` camgöbeği | dış hatlı kare | bir raster görüntü |
| **Dize** | `#aeb6bf` arduvaz gri | beşgen | metin |
| **Tetikleyici** | `#845ef7` mor | içi boş elmas | elle çalıştırılan bir düğümü çalıştıran bir darbe (yürütme) |
| **Any** | `#7c8a86` nötr gri | dolu daire (nokta ile aynı) | ne verirsen onu benimseyen esnek bir soket |

## Kablo rengi değeri izler

Bir kablo taşıdığı tipten rengini aldığı için, renk kodlaması size *akışı* bir bakışta söyler. **Any** soketi ilginç olan durumdur: içinden geçen şeyin **tipini benimser**. Bir `any` soketine bir bölge kabloladığınızda o soket ve kablosu bölge (turuncu) olarak okunur; noktalar kabloladığınızda mavi okunur. Gördüğünüz renk *canlı* tiptir — bu yüzden bir `any` kablosu bile taşıdığı şeyi tam olarak söyler.

## Kablo kalınlığı — tek bir değer mi, bir liste mi

<p align="center"><a href="../images/tr/diagrams/wire-thickness-legend.png"><img src="../images/tr/diagrams/wire-thickness-legend.png" width="260" alt="İnce bir kablo (tek bir değer), üstünde kalın bir kablo (bir liste — katı bir çekirdeğin etrafında yarı saydam bir kılıf)"></a></p>

Renk *hangi tip* bir kablo taşıdığını söyler; **kalınlık *kaç tane* olduğunu söyler.** Tek bir **değer** taşıyan bir kablo ince bir çizgidir. **Birden fazla şey** taşıyan bir kablo — birkaç nokta, bütün bir döşeme kümesi — **kalın**, katı bir çekirdeğin etrafında yarı saydam bir kılıf olarak çizilir.

Kalın bir kablo, o bağlantı boyunca hareket edenin tek bir öğe değil bir **liste** olduğunun ipucudur — ki bu önemlidir, çünkü bir liste üzerine konan bir işlem, içindeki her öğeye uygulanır.

> [!TIP]
> Bir kablo komşularından daha ağır görünüyorsa, bir liste taşıyor demektir. [Topla](node-collect) veya bir [Dizi](node-array) gibi bir düğümün aşağı akışındaki kalın kablolar, listenin işlemi atlattığını söyler.

## İlgili

- [Düğüm grafiği nasıl çalışır](overview) — düğümler, soketler, kablolar ve canlı hesaplama
- [Düğüm ekleme ve bağlama](adding-nodes)
- [Veri-tipi referansı](data-types)
