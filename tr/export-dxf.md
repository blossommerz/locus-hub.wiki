<!-- breadcrumb -->
[Ana Sayfa](Home) › DXF Dışa Aktarma

‹ Önceki: [SVG Dışa Aktarma](export-svg) | Sonraki: [Görsel içe aktarma](import) ›

# Kaydetme, Dışa Aktarma ve Dosyalar

<!-- /breadcrumb -->

# DXF Dışa Aktarma

*Tasarımınızı CAD, CAM ve makine değişimi için DXF olarak dışa aktarın.*

DXF, CAD ve CAM araçları ile birçok makine denetleyicisi için ortak değişim biçimidir. Locus, seçiminizi iki türde DXF olarak dışa aktarabilir, böylece karşı taraftaki yazılım veya makineyle eşleşebilirsiniz.

## Nasıl dışa aktarılır

İstediğinizi seçin, sonra **Dosya ▸ Dışa Aktar ▸ DXF**'i seçin ve bir tür belirleyin. SVG gibi, yalnızca seçili nesneler dışa aktarılır ve dosya doğrudan diske yazılır — masaüstü uygulamasında yerel bir Kaydet paneliyle (macOS'ta Finder, Windows'ta Dosya Gezgini), tarayıcıda doğrudan bir indirme olarak. Dışa aktarım milimetre cinsindendir.

## İki tür

- **R12** — daha eski, en yaygın uyumlu tür. Eski CAD/CAM yazılımları ve makine denetleyicileriyle maksimum uyumluluk için bunu seçin. Eğrisel yollar (elipsler ve Bézier eğrileri) gerçek eğriler yerine ince çok noktalı dış hatlar olarak gelir.
- **R2000** — eğrileri **tam** tutan daha yeni bir tür: elipsler elips kalır, Bézier eğrileri gerçek eğri (spline) kalır. Alt akıştaki aracın modern DXF'i anladığı ve mümkün olan en pürüzsüz geometriyi istediğiniz durumlarda bunu seçin.

> [!TIP]
> Alıcı makinenin neyi kabul ettiğinden emin değilseniz, **R12** ile başlayın — güvenli, evrensel seçimdir. Eğrilerin matematiksel olarak tam kalması gerektiğinde ve karşı tarafın bunu desteklediğini bildiğinizde **R2000**'e geçin.

## Katmanlar geçer

Her nesnenin üst düzey grup adı DXF dosyasında onun **katmanı** olur. Dışa aktarmadan önce çalışmanızı adlandırılmış gruplara organize etmek, CAD/CAM tarafında ekstra bir adım gerektirmeden düzenli, katmanlı bir dosya verir.

## Gruplar, renk ve kapsam

Gruplar, katmanları içinde DXF **blokları** olarak dışa aktarılır, böylece dosya kurduğunuz hiyerarşiyi korur. Her varlık kendi **rengini** taşır ve açısal değerler uygun bir derece glifi kullanır. SVG'de olduğu gibi, **noktalar** ve **ölçüler** de geçer — yalnızca kapalı şekiller değil.

**Ölçüler** pişirilmiş geometri olarak dışa aktarılır — uzatma çizgileri, ölçü çizgisi, değer metni ve dolu ok başları — hepsi özel bir **`Annotations`** katmanına yerleştirilir, böylece makine kesim yaparken o katmanı yok sayabilir. Ok başları, SVG dışa aktarımıyla eşleşen gerçek dolu şekillerdir (işaretçi değil); kesikli bir ölçü çizgisi DXF'te düz çizgiye döner (LightBurn ve Illustrator'ın okuduğu biçim), bu yüzden kesik çizgilere ihtiyacınız varsa SVG için saklayın.

## DXF'i SVG yerine ne zaman seçmeli

- CAD veya CAM yazılımınız DXF bekliyorsa (çoğu bekler).
- Makineniz veya CAD aracınız DXF okuyor ama SVG okumuyorsa.
- Geometriyi alt akıştaki bir araç zinciri için adlandırılmış katmanlara organize etmek istiyorsanız.

Çoğu kullanım için ve çizimi illüstrasyon araçlarına vermek için genellikle [SVG](export-svg) daha basittir. İkisi de tam ve milimetre cinsinden çıkar — seçim diğer programın neyi tercih ettiğine bağlıdır.

> [!NOTE]
> Tek bir düğümün geometrisini de doğrudan dışa aktarabilirsiniz: bir düğüme sağ tıklayın ve önce çizime gerçekleştirmeden **Şu olarak dışa aktar… ▸ DXF (çoklu doğru)** veya **DXF (spline)**'i seçin.

## İnce çizgi siyah dışa aktarım

**İnce çizgi siyah dışa aktarım** Ayarlar seçeneği SVG kadar DXF'e de uygulanır: açıkken, dışa aktarılan her varlık, dolgusuz veya kalınlıksız tek bir ince siyah çizgi olarak çıkar — bir kesici veya çizicinin beklediği biçim. Bkz. [İnce çizgi siyah dışa aktarım](export-svg#hairline-black-export).

## İlgili

- [SVG Dışa Aktarma](export-svg)
- [Görsel içe aktarma](import)
