<!-- breadcrumb -->
[Ana Sayfa](Home) › Klavye kısayolları

‹ Önceki: [Dil ve i18n](internationalization) | Sonraki: [Menü referansı](menus) ›

# Referans

<!-- /breadcrumb -->

# Klavye kısayolları

*Modelleme ve Düğümler pencereleri için klavye kısayolları.*

Locus'un iki penceresi vardır — Modelleme (çizim tuvali) ve Düğümler (düğüm grafiği düzenleyicisi) — ve birçok kısayol yalnızca birine özeldir. Araç harfleri ve delete, en son tıkladığınız panele yönlendirilir.

> [!NOTE]
> **Windows'ta**, aşağıdaki tablolarda **⌘** gösterilen her yerde **Ctrl**, **⌥** gösterilen her yerde **Alt** kullanın. Geri kalan her şey aynıdır.

> [!CAUTION]
> **Sürüme karşı doğrulayın**
> Kısayollar sürümler arasında gelişir. Uygulama menüleri her zaman her komutun yanında güncel tuş karşılıklarını gösterir — buradaki bir kısayol eşleşmiyorsa, menüleri gerçek kaynak olarak kabul edin.

## Modelleme penceresi

| Kısayol | Eylem |
|---|---|
| `V` / `P` / `L` / `C` | Araçları değiştir (seç, nokta, doğru, çember) |
| `Esc` | Mevcut eylemi iptal et, veya seçimi kaldır |
| `Return` / `Enter` | Son çizim komutunu tekrarla — Esc'e rağmen kalıcıdır. Boş tuvale sağ tıklamak aynısını yapar. Bkz. [Son komutu tekrarlama](canvas#repeating-the-last-command) |
| `Delete` / `Backspace` | Seçimi sil |
| `⌘A` | Tümünü seç |
| `⌘I` | Ters seçim |
| `⌘G` | Seçili nesneleri grupla |
| `⌘⇧G` | Seçili grubu çöz |
| `⌘Z` / `⌘⇧Z` | Geri al / Yinele |
| `⌘N` / `⌘O` | Yeni / Bir belge aç |
| `⌘S` / `⌘⇧S` | Kaydet (olduğu yere) / Farklı kaydet… |
| `⌘D` | Seçimi temiz, ayrılmış bir kopya olarak çoğalt |
| `⌘Y` | [Şematik modu](canvas#schematic-mode) aç/kapat — gri yer tutucu dolgular + ince çizgi sınırlar |
| `⌘;` | Tüm kılavuzları göster / gizle |
| `⌘⇧;` | Tüm kılavuzları kilitle / kilidini aç |
| `⌘9` | Sığdırmak için yakınlaştır — tüm geometriyi görünüme çerçeveler |
| `⌘0` | Yakınlaştırmayı %100'e sıfırla |
| `⌘8` | Seçime sığdırmak için yakınlaştır |
| `⌘=` / `⌘-` | İçeri / dışarı yakınlaştır |
| Ok tuşları | Seçili serbest noktaları kaydır |
| Shift + ok | On kat daha uzağa kaydır |
| Shift (çizerken) | Çizdiğiniz şekli kısıtla |

> [!NOTE]
> Bir değer alanına yazarken ortadan kaldırmasınlar diye, tümünü-seç ve ters-seçim yazarken bastırılır.

> [!NOTE]
> **Windows notu:** sığdırmak için yakınlaştırma eskiden Ctrl+Shift+0 tuşundaydı, ama Windows bu kombinasyonu işletim sistemi düzeyinde ayırıyor. Artık her platformda **Ctrl+9** tuşunda, böylece her zaman çalışır.

## Düğümler penceresi

| Kısayol | Eylem |
|---|---|
| `⌘G` / `⌘⇧G` | Bir arka plan grubu oluştur / dağıt |
| `⌘U` / `⌘⇧U` | Kablolar boyunca yukarı akışı / aşağı akışı seç |
| `⌘L` | Yerleşimi Düzenle (düğüm grafiğini otomatik düzenle) |
| `⌘C` / `⌘V` | Düğümleri kopyala / yapıştır |
| `⌘A` | Tüm düğümleri seç |
| `⌘D` | Seçili düğümleri çoğalt |
| `⌘F` | Bir düğüm bul (arama paletini açar) |
| `⌘Z` / `⌘⇧Z` | Geri al / Yinele (Modelleme'den ayrı bir geçmiş) |
| `⌘9` | Sığdırmak için yakınlaştır — tüm düğüm grafiğini çerçeveler |
| `⌘0` | Yakınlaştırmayı %100'e sıfırla |
| `⌘=` / `⌘-` | İçeri / dışarı yakınlaştır |
| `Tab` / `⇧Tab` | Düzenlenebilir değer alanları arasında ileri / geri git |
| Bir kabloya Alt-tıkla | Kabloyu yeniden şekillendirmek için bir geçiş noktası ekle |

> [!TIP]
> Düğümler penceresi, Modelleme penceresinden bağımsız, kendi geri alma geçmişini tutar. Birinde geri almak diğerine asla dokunmaz.

## Tuş bindirmesi (Video kayıt modu)

[Ayarlar…](preferences#video)'da **Video kayıt modu**'nu açın; Locus, ekran kaydı ve öğreticiler için, bastığınız her değiştirici kısayolu — tuş kapakları artı komut adı — pencerenin altına yakın bir çip olarak gösterir. Bu saf bir kaplamadır: tuş vuruşunu asla ele geçirmez, bu yüzden açıkken de yukarıdaki her şey tam olarak aynı şekilde çalışmaya devam eder. Anahtar ve ilgili fare düğmesi göstergesi için bkz. [Tercihler](preferences#video).
