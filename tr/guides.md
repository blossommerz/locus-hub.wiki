<!-- breadcrumb -->
[Ana Sayfa](Home) › Kılavuzlar

‹ Önceki: [Cetveller](rulers) | Sonraki: [Referans görüntüler](reference-images) ›

# Açıklama

<!-- /breadcrumb -->

# Kılavuzlar

*Yapınızı hizalamak ve ona yapıştırmak için tuvale referans çizgileri sürükleyin.*

<p align="center"><a href="../images/tr/diagrams/rulers-guides-guides.png"><img src="../images/tr/diagrams/rulers-guides-guides.png" width="560" alt="Dikey ve yatay camgöbeği renginde birer kılavuz çizgisi bulunan modelleme penceresi. İmleçle bir kılavuz üst cetvel şeridinden aşağı sürükleniyor; dolu mavi bir nokta bir noktanın kılavuza yapıştığını, mavi bir daire-ve-artı işareti de iki kılavuzun kesiştiği bir kesişimi gösteriyor."></a></p>

Kılavuz, nesneleri hizalamak için tuvale yerleştirdiğiniz düz bir referans çizgisidir. Yatay bir kılavuz sabit bir yükseklikte soldan sağa uzanır; dikey bir kılavuz ise sabit bir konumda yukarı-aşağı uzanır. Kılavuzlar yazdırılmayan yardımcılardır — geometri hâline gelmezler, inşa ettiğiniz hiçbir şey onlara bağlı değildir ve SVG dışa aktarımının dışında bırakılırlar. Yine de dosyanızla birlikte kalırlar: kaydedilirler, geri alınabilirler, seçilebilirler ve diğer nesneler gibi Katmanlar panelinde görünürler.

### Kılavuz oluşturma

Önce cetvelleri açın (Görünüm ▸ Cetvelleri Göster), ardından bir cetvelden içe doğru sürükleyin:

- **Üst** cetvel şeridinin içine basıp aşağı sürükleyerek bir **yatay** kılavuz çıkarın.
- **Sol** cetvel şeridinin içine basıp içeri sürükleyerek bir **dikey** kılavuz çıkarın.

Kılavuz imlecinizi izler ve bıraktığınız yere yerleşir. Cetvel şeridinin üzerine geri bırakırsanız iptal edilir. Kılavuzlar geometrinizin üzerinde ince camgöbeği çizgiler olarak çizilir; hepsini Görünüm ▸ Kılavuzları Göster ile (oturumlar arasında hatırlanır) — ya da klavyeden elinizi kaldırmadan **⌘;** ile gizleyip gösterebilirsiniz.

Bir kılavuzu göz kararı yerleştirmek zorunda değilsiniz. Bir kılavuz oluştururken, onu cetvelden sürükleyip yerine itmek yerine, nereye yerleşeceği için **tam bir koordinat yazabilirsiniz** — dikey bir kılavuz için X'i, yatay bir kılavuz için Y'yi, geçerli biriminizde. İstediğiniz konumu zaten biliyorsanız kullanışlıdır.

### Ayarlama ve kaldırma

- **Yeniden konumlandırma:** bir kılavuzu seçin ve yeni bir noktaya sürükleyin.
- **Tam bir konum yazma:** Katmanlar panelinde bir kılavuzu açın ve koordinatını doğrudan düzenleyin — dikey bir kılavuz için X, yatay bir kılavuz için Y, geçerli biriminizde. Kılavuzlar elle yerleştirildiğinden bu değer her zaman düzenlenebilir.
- **Hepsini kilitleme:** tüm kılavuzları aynı anda kilitlemek için **⌘⇧;** tuşlarına basın (zaten kilitli olanlar varsa hepsinin kilidini açar) — çalışırken birini yanlışlıkla itmemeniz için hizalama çizgilerinizi dondurmanın hızlı bir yolu, sonra tekrar serbest bırakabilirsiniz. Kilitli bir kılavuz yine de yapıştırma yapar; sadece sürüklenemez.
- **Silme:** diğer nesneler gibi kaldırın.

### Kılavuzlara yapıştırma

Düzen ▸ Kılavuzlara Yapış'ı açın (Noktalara Yapış ve Kesişimlere Yapış'ın yanında yer alır); yeni noktalar, siz onları yerleştirirken veya sürüklerken yakındaki kılavuzlara tutunur — x en yakın dikey kılavuza, y en yakın yatay kılavuza, her biri bağımsız olarak çekilir. Bu, hem bir nesne yerleştirirken hem de serbest bir noktayı sürüklerken çalışır. Birden fazlası menzildeyken nokta ve kesişim yapıştırmaları kılavuz yapıştırmalarına göre önceliklidir. Kılavuz yapıştırmasının uygulanması için Kılavuzları Göster'in açık olması gerekir ve bu anahtar her oturumda sıfırlanır.

Bir yapıştırma gerçekleştiğinde görsel bir onay alırsınız:

- Tek bir kılavuza düz bir yapıştırma, dolu mavi bir nokta gösterir.
- Gerçek bir **kesişime** denk gelen bir yapıştırma, olağan kesişimler için kullanılan aynı işaretle — bir daire-ve-artı işaretiyle gösterilir. Bir kesişim, ya iki kılavuzun buluşmasıdır ya da bir kılavuzun yapınızın bir parçasını kesmesidir.

> [!TIP]
> Bir kılavuzun çizgisi sonsuz kabul edildiğinden, eğrilerinizden birini kestiği yere yapıştırabilir ve oraya gerçek bir nokta bırakabilirsiniz — fazladan yapı kurmadan bir hizalamayı işaretlemenin hızlı bir yolu.

> [!NOTE]
> Kılavuzları içeri sürüklemek, cetvellerin görünür olmasını gerektirir. Birini çıkaramıyorsanız Görünüm ▸ Cetvelleri Göster'in açık olduğunu kontrol edin. Bkz. [Cetveller](rulers).
