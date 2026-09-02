<!-- breadcrumb -->
[Ana Sayfa](Home) › Ayarlar

‹ Önceki: [Sürümleme](versioning) | Sonraki: [Renk temaları](themes) ›

# Ayarlar ve Dil

<!-- /breadcrumb -->

# Ayarlar

*Çalışma birimlerini ayarlayın, komut paletinin nasıl sıraladığını ince ayarlayın ve görünüm ayarlarını oturumlar arasında koruyun.*

Locus, uygulamanın çalışırken nasıl göründüğünü ve davrandığını şekillendiren küçük bir ayarlar kümesi tutar. Onlara uygulama menüsündeki **Ayarlar…**'dan ya da **⌘,** (Windows'ta **Ctrl+,**) ile ulaşırsınız.

> [!TIP]
> Ayarlar *davranış* içindir — birimler, hareket ettirme adımı, komut paleti. Uygulamanın **renklerini** değiştirmek için, ayrı **Renk temaları…** iletişim kutusunu kullanın (uygulama menüsünde Ayarlar…'ın hemen altında). Bkz. [Renk temaları](themes).

> [!CAUTION]
> **Sürüme karşı doğrulayın**
> Ayarlar sistemi hâlâ inşa ediliyor. Ayar listesinin büyümesini bekleyin ve tam seçenekleri çalıştırdığınız sürüme karşı doğrulayın.

## Çalışma birimleri

Locus'ta geometri her zaman milimetre olarak saklanır, ama *gördüğünüz ve yazdığınız* birimleri siz seçersiniz. Şunlardan seçin:

- Milimetre
- İnç
- Fit
- Metre

Çalışma birimini değiştirmek yalnızca Katmanlar panelinin X/Y alanlarındaki sayıları **yeniden etiketler** — geometrinizi asla yeniden ölçeklendirmez. 25,4 mm ölçen bir çember, inç'e geçtiğinde basitçe 1,0 in olarak okunur. Değişiklik canlı uygulanır: panel yeniden yükleme olmadan yerinde yeniden etiketlenir.

Aynı birim, ok tuşu hareket ettirme adımını da yönlendirir (aşağıya bakın), bu yüzden varsayılan 0,1'lik bir adım milimetrede 0,1 mm olarak okunur ve birim değiştirdiğinizde doğal olarak ölçeklenir.

### Düğüm grafiği her zaman milimetredir

Çalışma birimi yalnızca **modelleme** tarafını yeniden etiketler. Düğüm grafiği onu takip etmez — **düğüm sayı girişleri, çalışma biriminiz ne olursa olsun her zaman milimetredir**. Düğüm tarafında hiçbir şey birim-duyarlı değildir, çünkü bir düğümün sayılarının hepsi uzunluk değildir: Adet X ve Boşluk X yan yana oturur, Tohum, Dizin ve Açı ise hiç uzunluk değildir. Onları yeniden etiketlemek için mantıklı tek bir birim yoktur, bu yüzden mm'de kalırlar.

Bu, mm'de çalıştığınız sürece sorun değildir. Ama çalışma biriminiz mm *olmadığı* anda, iki panel birbirine benzeyen ama farklı anlamlara gelen sayılar gösterir — Katmanlar panelindeki bir `25`, 25 inçtir, bir düğümdeki `25` ise 25 milimetredir. Bu yüzden Locus bunu açıkça söyler: düğüm panelinin üstünde, simge çubuğunun hemen altında bir uyarı şeridi belirir, şöyle okunur:

> ⚠ Düğüm değerleri Milimetre — çalışma birimi İnç

temanın Seçim Vurgusu ile çizilir, böylece gözden kaçması zor olur. Yalnızca çalışma birimi mm değilken oradadır — milimetreye geri dönün, kendiliğinden temizlenir. Şeritteki **×** ile de kapatabilirsiniz; uygulamanın o çalıştırması boyunca kapalı kalır (düğüm penceresini kapatıp yeniden açmak onu geri getirmez) ve gerçek bir yeniden başlatmada ya da bir sonraki mm'den çıkışında yeniden devreye girer.

## Hareket ettirme adımı

Modelleme paneli odaklanmışken ve bir alana yazmıyorken, ok tuşları seçili serbest noktaları küçük bir adımla hareket ettirir. On kat daha uzağa hareket etmek için **Shift**'i basılı tutun. Temel adımı, mevcut çalışma biriminde ifade edilerek (varsayılan 0,1) Ayarlar'da belirlersiniz.

## Otomatik kaydetme aralığı

Locus'un çalışmanın bir arka plan **kurtarma anlık görüntüsünü** ne sıklıkla yazdığı, saniye cinsinden — **varsayılan 120**. Anlık görüntü, kenara alınan bir güvenlik ağıdır; kaydedilmiş `.locus` dosyanıza asla dokunmaz ve uygulama beklenmedik şekilde kapanırsa bir sonraki başlatma kurtarılan çalışmayı geri yüklemeyi önerir. Tam resim için bkz. [Kaydetme ve açma](save-open).

Otomatik kaydetme **lisanslı bir özelliktir** — Locus kopyanız lisanslıyken aralık uygulanır.

## İşaret uzunluğu

Milimetre cinsinden iki ayar, [pergel ve cetvel](compass-straightedge) araçlarının bıraktığı işaretlerin varsayılan uzunluğunu belirler — biri **pergel** (yay) işaretleri, biri **cetvel** (doğru) işaretleri için. Bu yalnızca başlangıç uzunluğudur; herhangi bir işareti sonradan Yukarı/Aşağı oklarıyla yeniden boyutlandırabilirsiniz.

## Komut sıralama sınırı

Komut paleti en çok hangi komutları kullandığını öğrenir ve onları üste doğru yüzdürür. Denetimsiz bırakılırsa, bir zamanlar düzinelerce kez çalıştırdığınız bir komut — çalışma modunu değiştirseniz bile — sonsuza dek üstte sabitli kalabilir.

**Komut sıralama sınırı**, tek bir komutun geçmişinin bu sıralamada ne kadar ağırlık taşıyabileceğini sınırlar. Bir komut sınıra ulaştığında, ekstra kullanımlar onu daha yükseğe itmeyi bırakır, böylece sıralama şu anda ne yaptığına duyarlı kalır.

- Varsayılan sınır: 10
- Minimum: 1
- Değiştirdikçe canlı kaydedilir

Önceden çok yüksek geçmiş sayısına sahip bir komutun varsa, sınır okuma sırasında da uygulanır — bu yüzden bir mod değişiminden sonra üstte takılı kalmaz.

## Noktaları otomatik gizle

Varsayılan olarak kapalıdır. Açıkken, bir işlemin **yan ürün olarak oluşturduğu** noktalar — eğri çizerken biriken ekstra noktalar — işlem bittiği anda gizlenir, böylece yoğun bir yapı okunaklı kalır. Taşınmazlar veya gruplanmazlar: tam olarak oldukları yerde kalırlar, çözülmeye ve yapışmaya devam ederler, Katmanlar satırlarını korurlar ve kendi göz anahtarından geri gelirler.

Üç kural, korumak istediğiniz bir şeyi gizlemesini önler:

- İşlemden önce zaten orada olan noktalara asla dokunulmaz.
- İşlemin *dışından* bir şeyin bağlı olduğu oluşturulmuş bir nokta görünür kalır — artık iskele değil, çizimin bir parçasıdır.
- Tüm amacı noktalar olan bir işlem — Nokta, Orta nokta, Kesişim — onları rahat bırakır.

## Izgara ve eksen görünümü

Locus, ızgara ve eksenlerin gösterilip gösterilmediği gibi görünüm ayarlarını hatırlar — ızgaranın, eksenlerin ve nokta etiketlerinin gösterilip gösterilmediği gibi — böylece çalışma alanınız oturumlar arasında bıraktığınız gibi geri gelir.

> [!TIP]
> Çoğu ayar değiştirdiğiniz anda uygulanır. Tek istisna, her menü ve etiketin yeniden inşa edilmesi için pencereyi yeniden yükleyen dildir — bkz. [Dil ve uluslararasılaştırma](internationalization).
