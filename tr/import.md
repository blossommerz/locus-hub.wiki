<!-- breadcrumb -->
[Ana Sayfa](Home) › Sanat Eserlerini İçe Aktarma

‹ Önceki: [DXF Dışa Aktarma](export-dxf) | Sonraki: [Sürümleme](versioning) ›

# Kaydetme, Dışa Aktarma ve Dosyalar

<!-- /breadcrumb -->

# Sanat eserlerini içe aktarma

*SVG vektör sanatını, üzerine inşa edebileceğiniz Locus geometrisi olarak bir tasarıma getirin.*

Var olan vektör sanat eserlerini bir tasarıma çekebilir ve onu gerçek Locus geometrisi olarak ele alabilirsiniz — üzerine inşa edebileceğiniz, yapıştırabileceğiniz ve kendi yapınızla birlikte üzerinde çalışabileceğiniz bir şey.

## SVG içe aktarma

**Dosya ▸ İçe Aktar ▸ SVG**'yi seçin (komut paletinden *İçe Aktar: SVG Dosyası…* olarak da kullanılabilir). Sanat eserinin yolları Locus geometrisi olarak gelir: doğrular doğru kalır, çemberler ve dairesel yaylar tam olarak aktarılır, Bézier eğrileri ise gerçek eğriler olarak gelir.

İçe aktarma tamamlandığında görünüme sığdırılır ve kısa bir mesaj kaç şeklin geldiğini ve herhangi bir şeyin yaklaşıklaştırılmasının gerekip gerekmediğini bildirir.

### Tam hassasiyette içe aktarma

Sanat eserinden gelen koordinatlar **tam hassasiyette** getirilir — her eğri boyunca noktalar asla yuvarlanmaz. Bu, sıkı, iç içe geçen desenler için önemlidir: birleşmesi amaçlanan köşeler, içe aktarımdan sonra da tam olarak birleşmeye devam eder, böylece dikişlerde hiçbir şey kaymaz.

> [!NOTE]
> Gerçek anlamda eliptik veya döndürülmüş bir yay, tam bir eğri olarak aktarılamayan tek durumdur — bunun yerine ince, çok noktalı bir taslak olarak gelir; bu gerçekleştiğinde içe aktarma mesajı size bildirir.

### Katmanlar gruplara dönüşür

SVG katmanları korunur. Her katman (ve iç içe geçmiş her alt katman), iç içe geçme yapısı korunarak **adlandırılmış bir grup** olarak gelir ve tüm içe aktarma dosyanın adını taşıyan tek bir grup içine sarılır. Bu, çok katmanlı bir parçanın tam olarak oluşturulduğu gibi düzenli kalmasını sağlar; düz çalışmayı tercih ederseniz grubu çözebilirsiniz.

### İçe aktarılan sanat eserinin üzerine inşa etme

İçe aktarılan yollar yalnızca sabit bir arka plan değildir — yapınıza katılırlar:

- Sanat eserinin her tanımlayıcı köşesi, yapıştırabileceğiniz ve üzerinden inşa edebileceğiniz (doğru parçaları, çemberler, orta noktalar, kesişimler vb.) bir **referans noktası** kazanır. Bu noktalar dağınıklığı önlemek için varsayılan olarak gizlidir, ama gerçektirler — onları göstermek için bir yolun görünürlüğünü değiştirin.
- İçe aktarılan bir yol ile kendi yapı geometriniz arasında, herhangi iki nesneyi kestirdiğiniz şekilde **açık kesişimler** alabilirsiniz. Yolu ve diğer nesneyi seçin, kesiştikleri yere kesişimi yerleştirin.

> [!TIP]
> Sanat eserini içe aktarmak onu yeniden şekillendirmez — yollar pişirilmiş olarak gelir. Sanat eserinin kendi eğrilerini düzenlemek yerine, referans noktalarını ve kesişimleri kullanarak sanat eserinin *çevresinde* ve *ondan* inşa edin.

## DXF içe aktarma

> [!CAUTION]
> **Sürümünüzle doğrulayın**
> DXF **içe aktarma** planlanıyor ama yapıldığı doğrulanmadı. DXF *dışa aktarma* bugün çalışıyor (bkz. [DXF Dışa Aktarma](export-dxf)) ve DXF içe aktarma yol haritasında yer alıyor, ama bu yazının yazıldığı sırada sizin sürümünüzde mevcut olmayabilir. Sürümünüzü Hakkında penceresinden kontrol edin ve buna güvenmeden önce mevcut sürümle doğrulayın. Dışarıdan sanat eseri getirmek için şimdilik yukarıdaki **SVG içe aktarma**'yı kullanın.

## Raster görüntüler

Bir fotoğrafı veya taramayı geometri olarak değil, iz sürme arka planı olarak yerleştirmek için bunun yerine bir [referans görüntü](reference-images) kullanın — bunlar üzerinden iz sürmek içindir ve asla kesilebilir yollara dönüşmez.

## İlgili

- [SVG Dışa Aktarma](export-svg)
- [Kaydetme ve Açma](save-open)
