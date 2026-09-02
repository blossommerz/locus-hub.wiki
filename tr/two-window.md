<!-- breadcrumb -->
[Ana Sayfa](Home) › İki-pencere modu

‹ Önceki: [Düğümlere dönüştür](convert-to-nodes) | Sonraki: [17 duvar kağıdı grubu](wallpaper-groups) ›

# Modelleme ve Düğümleri Köprülemek

<!-- /breadcrumb -->

# İki-pencere modu

*Modelleme ve Düğümler pencerelerini senkronize kalan ayrı pencereler olarak açın.*

<p align="center"><a href="../images/tr/diagrams/two-window.png"><img src="../images/tr/diagrams/two-window.png" width="100%" alt="Yan yana iki uygulama penceresi. Modelleme penceresi elle çizilmiş yapıyı (tanımlayıcı noktalarıyla bir altıgen) tutar ve yapının sahibidir; Düğümler penceresi düğüm grafiğini (Kaydırıcı → Dizi → Önizleme) tutar ve düğüm grafiğinin sahibidir. Aralarında senkronize etiketli kesikli iki yönlü bir bağlantı çalışır — yalnızca girişler karşıya geçer ve her pencere geometrisini yerel olarak yeniden üretir."></a></p>

Varsayılan olarak Modelleme ve Düğümler panelleri bir ayırıcıyla bölünmüş tek bir pencereyi paylaşır. Bunları ayrıca **iki ayrı pencere** olarak da açabilirsiniz — küçük bir ekranda (kaydırıcıları ayarlamak için büyük bir model penceresi artı küçük bir düğüm penceresi) veya iki monitör boyunca kullanışlı.

## İkinci bir pencere açmak

**Pencere** menüsünden **Düğüm Düzenleyiciyi Yeni Pencerede Aç**'ı seçin. Düğüm düzenleyici kendi penceresinde açılır ve ana pencere yalnızca modeli gösterecek şekilde geçer — ikisi de senkronize kalır.

Klasik tek-pencere yerleşimi değişmez; iki-pencere modu tamamen katkısaldır.

## Tek pencereye geri birleştirmek

İşiniz bittiğinde, düğüm düzenleyiciyi ana pencereye geri yerleştirip tek bölünmüş-panel yerleşimine dönmek için **Pencere** menüsünden **Pencereleri Birleştir**'i seçin. İki görünüm, aralarındaki ayırıcıyla, tam olarak bıraktığınız yerde tek bir pencerede yeniden birleşir — gidiş-dönüşte grafikte veya yapıda hiçbir şey kaybolmaz. (Pencereler zaten birleştirilmişse, komut size bunu söyler.)

## İki pencere nasıl senkronize kalır

Her pencere uygulamanın tamamını çalıştırır ve kendi geometrisini hesaplar; yalnızca kompakt **girişler** — düğüm grafiği ve elle çizilmiş yapı — aralarında hareket eder. Üretilen geometri (bir yarım ton alanı gibi) kablo üzerinden gönderilmek yerine her pencerede yerel olarak yeniden üretilir.

Sahiplik, düzenlemelerin birbirini ezmemesi için bölünmüştür: **düğüm penceresi düğüm grafiğinin sahibidir**, **model penceresi yapının sahibidir** ve her biri yalnızca kendi tarafını yayınlar. Düğüm penceresine bir kaydırıcı ekleyin ve modelin tepki verdiğini izleyin; model penceresine bir nokta çizin ve düğüm grafiğinin onu gördüğünü görün.

## Bilinmesi gerekenler

- **Dosya** menüsü yalnızca model penceresinde yaşar — belgenin sahibi odur, böylece tek bir kaydetme sahibi vardır.
- **⌘S düğüm penceresinden de çalışır.** Dosya menüsünü yalnızca model penceresi taşısa da, düğüm penceresinde Kaydet'e basmak o tek kaydetme sahibi üzerinden yönlendirilir ve belgeyi yazar — önce model penceresine geri tıklamanız gerekmez.
- Yerel menü çubuğu, hangi pencere odaklanmışsa onu izler.

> [!CAUTION]
> **Masaüstü özelliği, hâlâ olgunlaşıyor**
> İki-pencere modu bir masaüstü uygulaması özelliğidir (ikinci bir tarayıcı sekmesi geliştirme-modu eşdeğeridir). Birkaç iyileştirme — pencereler arası geri alma, pencereler arası sürükle-bırak — hâlâ devam ediyor. Mevcut davranışı yapınıza karşı doğrulayın.
