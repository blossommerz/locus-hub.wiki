<!-- breadcrumb -->
[Ana Sayfa](Home) › .locus dosyası

‹ Önceki: [Alan farkındalıklı düğümler](field-nodes) | Sonraki: [Kaydetme ve açma](save-open) ›

# Kaydetme, Dışa Aktarma ve Dosyalar

<!-- /breadcrumb -->

# .locus dosyası

*Locus Studio'nun kaydedilen bir tasarımda neyi sakladığı ve neden tam bıraktığınız gibi yeniden açıldığı.*

Bir Locus tasarımı, tek, kendi kendine yeten bir dosyaya kaydedilir. Tek bir dosya tasarımla ilgili her şeyi tutar — hiçbir şey yanında tutmanız gereken bir yan dosyada veya ayrı bir kütüphanede yaşamaz.

## İçinde ne var

Bir `.locus` dosyası üç şeyi birlikte saklar:

- **Yapınız** — çizdiğiniz her nokta, doğru, çember, yay, bölge ve boolean, tam olarak yerleştirdiğiniz şekliyle.
- **Düğüm grafiğiniz** — tasarımın üretici tarafı: düğümler ve aralarındaki kablolar.
- **İkisi arasındaki köprü** — hangi düğüm çıkışının çizimdeki hangi geometri parçasını ürettiğini kaydeden bağlantılar.

Üçü birlikte taşındığından, kaydedilmiş bir tasarım kendi başına eksiksizdir. Onu taşıyabilir, yedekleyebilir veya başka bir makineye verebilirsiniz; tek, bozulmamış bir belge olarak yeniden açılır.

## Açılışta yeniden değerlendirme

Düğümlerinizin ürettiği her şey, dosyayı açtığınızda yeniden hesaplanır. Saklanan sonuç ilk anda gördüğünüz şeydir, ancak düğüm grafiği yeniden değerlendirilir; böylece tasarım yüklendiği anda tekrar canlı hale gelir — donmuş değil, ayarlamaya hazır.

Üretilen bir desenin, düğüm grafiğinin başka bir yerinde yapılan düzenlemelerden sonra bile doğru şekilde geri gelmesinin nedeni budur: dosya sadece resmi değil, tarifi hatırlar.

## Dosya uzantısı

Yeni tasarımlar **`.locus`** uzantısıyla kaydedilir.

**`.locus.json`** olarak kaydedilmiş eski tasarımlar hâlâ normal şekilde açılır — bunları dönüştürmenize gerek yok. Böyle bir dosyayı tekrar kaydettiğinizde, tercih ettiğiniz ismi koruyun; ikisi de tanınır.

> [!TIP]
> `.locus` dosyasını ana kaynak olarak ele alın. SVG veya DXF gibi dışa aktarımlar, çıktı için tek yönlü, düzleştirilmiş anlık görüntülerdir — yapınızı veya düğüm grafiğinizi geri taşımazlar. Tasarımı daha sonra düzenlemek isteyecekseniz `.locus` dosyasını saklayın. Bkz. [SVG dışa aktarma](export-svg) ve [DXF dışa aktarma](export-dxf).

## İlgili

- [Kaydetme ve açma](save-open)
- [Sürümleme](versioning)
