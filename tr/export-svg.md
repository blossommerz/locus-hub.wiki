<!-- breadcrumb -->
[Ana Sayfa](Home) › SVG Dışa Aktarma

‹ Önceki: [Kaydetme ve açma](save-open) | Sonraki: [DXF Dışa Aktarma](export-dxf) ›

# Kaydetme, Dışa Aktarma ve Dosyalar

<!-- /breadcrumb -->

# SVG Dışa Aktarma

*Bir seçimden tam vektör yolları dışa aktarın.*

Locus, geometrinizi temiz, tam bir SVG olarak dışa aktarır — diğer araçların istediği türde temiz bir vektör dosyası. Eğriler eğri kalır; hiçbir şey arkadan küçük düz parçalara kesilmez.

## Nasıl dışa aktarılır

İstediğiniz nesneleri seçin, sonra **Dosya ▸ Dışa Aktar ▸ SVG**'i seçin (Dosya menüsünün Dışa Aktar grubu altında). Bir dosya adı istenir ve dosya doğrudan diske yazılır — masaüstü uygulamasında yerel bir Kaydet paneliyle (macOS'ta Finder, Windows'ta Dosya Gezgini), tarayıcıda doğrudan bir indirme olarak.

Yalnızca **seçtiğiniz** dışa aktarılır. Gruplar otomatik olarak üyelerine açılır, bu yüzden bir grubu seçmek içindeki her şeyi dışa aktarır.

## Yüzeyler değil, tam yollar

Her şekil kendi gerçek vektör biçiminde yazılır:

- **Doğru parçaları** doğru olarak dışa aktarılır.
- **Çemberler** gerçek çember olarak dışa aktarılır.
- **Yaylar** gerçek yay olarak dışa aktarılır.
- **Bölgeler ve boole işlemleri** tam dış hat yolları olarak dışa aktarılır (tam çember dış hattı düz bir çembere geri döner).

Sonuç **milimetre** cinsinden ölçülür, bu yüzden herhangi bir iş akışına gerçek boyutta düşer. Yollar yüzeysel değil tam olduğundan, kenarlar pürüzsüz çıkar — çıktı kalitesini yüksek tutan da budur.

> [!NOTE]
> Birkaç nesne türü dışa aktarılamaz ve basitçe atlanır: **noktalar**, **sonsuz doğrular** ve **ışınlar**. Dışa aktarımla birlikte nelerin atlandığının bir sayısı gelir, böylece bir şeyin dışarıda kalıp kalmadığını bilirsiniz. Eliptik yaylar "tam"ın tek istisnasıdır — ince çok noktalı bir eğri olarak gelirler.

## Dolgular da dışa aktarılır

Kapalı şekiller **dolgularını** SVG'ye taşır. Dolu bir çember, elips veya bölge dolgu rengiyle dışa aktarılır ve saydamlığı bir `fill-opacity` özniteliği olarak gelir (yalnızca tam değilken yazılır). Açık şekillerin dolduracak bir şeyi yoktur ve yalnızca kontur olarak dışa aktarılır.

> [!NOTE]
> Her bölge dış hattı kendi yolu olarak dışa aktarılır, bu yüzden bir **boole-fark deliği** delmek yerine dolu görünür. Tek bir dolu çember veya basit bir bölge için — yaygın durum — dolgu tam olarak gördüğünüz gibi çıkar.

## Dosyadaki gruplar ve katmanlar

Yapınız dışa aktarıma taşınır: bir grup, katmanının içinde yuvalanmış, SVG içinde iç içe bir `<g>` olur, böylece dosya düz bir yol yığını yerine kurduğunuz aynı hiyerarşiyle açılır. Ve yalnızca kapalı şekiller değil — **noktalar** küçük çember işaretleri olarak gelir ve **ölçüler de dışa aktarılır** (aşağıya bak).

## Ölçüler ek açıklama olarak dışa aktarılır

Ölçüler gerçek, pişirilmiş geometri olarak dışa aktarılır — uzatma çizgileri, ölçü çizgisi, değer metni ve ok başları, hepsi birlikte — tek bir üst düzey **`Annotations`** grubunun altında yuvalanmış. İki şey onları taşınabilir kılar:

- **Ok başları gerçek dolu şekiller olarak pişirilir**, SVG `<marker>` öğeleri olarak değil. İşaretçiler yalnızca web'e özgü bir kolaylıktır ve Illustrator'a kayıpla içe aktarılır, DXF veya lazer içe aktarıcılarında hayatta kalmaz; pişirilmiş dolu bir üçgen (ya da açık ok / işaret) değişmeden gidip gelir. Baş stili, uç başına açık/kapalı ve boyut, ölçünün **Başlar** ayarından gelir — bkz. [Ölçüler](dimensions).
- **Kendi `Annotations` katmanlarında otururlar**, böylece bir kesim veya çizim araç zinciri geometriniz kesilirken onları basitçe yok sayabilir.

Kesikli bir ölçü çizgisi SVG'de korunur; [DXF](export-dxf) onu düz çizgiye döndürür.

## Referans görüntüler dışa aktarılmaz

Arka plan olarak yerleştirdiğiniz herhangi bir referans görüntü yalnızca bir çizim yardımcısıdır — dışa aktarılan SVG'de hiç görünmez. Yalnızca kullanmaya hazır vektör geometrisini alırsınız. Bkz. [referans görüntüler](reference-images).

## Tek bir düğümün çıktısını dışa aktarma

Onu dışa aktarmadan önce bir düğümü çizime gerçekleştirmeniz gerekmez. Bir düğüme sağ tıklayın ve o düğümün kendi geometrisini doğrudan düğüm grafiğinden dışa aktarmak için **Şu olarak dışa aktar… ▸ SVG**'i seçin — tek bir oluşturulmuş parçayı doğrudan çekmek için kullanışlı.

> [!TIP]
> Çoğu kullanım için ve sanatı diğer uygulamalara vermek için SVG'yi seçin. CAD veya CAM yazılımına besliyorsanız, genellikle [DXF](export-dxf) daha iyi uyar.

## İnce çizgi siyah dışa aktarım

Kesim ve çizim için, Ayarlar'da **İnce çizgi siyah dışa aktarım**'ı açın — hem **SVG hem de DXF**'i kapsar. Açıkken, dışa aktarılan her yol dolgusunu, kontur rengini ve kontur kalınlığını bırakır ve ekrandaki mürekkeplerin yerine bir lazer kesicinin veya kalem çizicinin beklediği biçim olan tek bir ince **siyah ince çizgi** olarak çıkar. Hem tüm-model dışa aktarımına hem de [tek bir düğümün dışa aktarımına](#exporting-a-single-nodes-output) aynı şekilde uygulanır.

## İlgili

- [DXF Dışa Aktarma](export-dxf)
- [.locus dosyası](locus-format)
