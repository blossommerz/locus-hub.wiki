<!-- breadcrumb -->
[Ana Sayfa](Home) › Referans görüntüleri

‹ Önceki: [Kılavuzlar](guides) | Sonraki: [Katmanlar paneli](layers-panel) ›

# Ek Açıklama

<!-- /breadcrumb -->

# Referans görüntüleri

*İzlemek veya hizalamak için çalışmanızın arkasına bir arka plan olarak raster bir görüntü bırakın.*

Bir referans görüntüsü, üzerinde çalışmak için tuvale yerleştirdiğiniz bir resimdir — bir eskiz, bir fotoğraf, bir tarama, mevcut bir desen — böylece onu izleyebilir veya yapınızı ona karşı hizalayabilirsiniz. Yalnızca bakılacak bir şey olarak her şeyin arkasında oturur. Geometri değildir: hiçbir şey ona yapışmaz, hiçbir şey ona bağlı değildir ve dışa aktarılmaz.

### Bir görüntü yerleştirmek

Dosya ▸ Görüntü içe aktar'ı kullanın ve bir resim seçin. Kendi piksel boyutunda, başlangıç noktasına ortalanmış olarak tuvale düşer.

Görüntü, alt-sol ve alt-sağındaki **iki köşe noktasıyla** sabitlenir. Bu iki nokta nerede oturduğunu, ne kadar büyük olduğunu ve nasıl döndürüldüğünü belirler — en-boy oranı kilitli kalır, bu yüzden asla oranın dışına uzamaz. Tüm resmi taşımak, yeniden boyutlandırmak veya döndürmek için köşelerden birini sürükleyin.

### Onu ayarlamak

- **Taşıyın / ölçekleyin / döndürün:** iki köşe noktasını sürükleyin.
- **Soluklaştırın:** görüntüyü seçin ve Katmanlar stil şeridinde saydamlığını değiştirin. Alfayı düşürmek, yapının soluk bir arka plan üzerinde net okunmasını sağlar — izlemek için kullanışlı.

Resim tasarım dosyanızın içinde kaydedilir, bu yüzden bir referans görüntüsü olan bir tasarım kendi kendine yeterli kalır ve onunla birlikte taşınır.

### Yalnızca bir referanstır

Bir referans görüntüsü bir arka plandan başka bir şey değildir:

- Yapınız ona asla bağlanmaz — görüntü üzerinde yapışılacak bir şey yoktur.
- Her zaman yığının en altında, tüm geometrinin altında oturur.
- SVG dışa aktarımının dışında bırakılır. Üzerine çizdikleriniz dışa aktarılır; arka plan dışa aktarılmaz.

### Görüntü-güdümlü bir alanla aynı şey değildir

Bir görüntüyü arka plan olarak bırakmak, bir görüntüyü bir tasarımı **yönlendirmek** için kullanmaktan farklıdır. Düğüm grafiği tarafında bir görüntüyü örnekleyebilirsiniz, böylece açık ve koyu değerleri parametreleri uzayda yönlendirir — örneğin bir fotoğrafı parlaklığıyla büyüyüp küçülen noktalardan oluşan bir alana dönüştürmek (bir yarım ton). Bu, pasif bir arka plan değil, gerçek geometri üreten canlı, parametrik bir görüntü kullanımıdır.

Resmin elini yönlendirmek yerine deseni şekillendirmesini istiyorsanız, bkz. [alan hattı](pipeline).

> [!NOTE]
> Genel kural: *gözle izlemek veya hizalamak* istediğinizde bir referans görüntüsü içe aktarın; görüntünün kendisinin geometri *üretmesini* istediğinizde görüntü-güdümlü bir alan kullanın.
