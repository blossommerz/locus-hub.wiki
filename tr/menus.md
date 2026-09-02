<!-- breadcrumb -->
[Ana Sayfa](Home) › Menü referansı

‹ Önceki: [Klavye kısayolları](shortcuts) | Sonraki: [Veri türü referansı](data-types) ›

# Referans

<!-- /breadcrumb -->

# Menü referansı

*Modelleme veya Düğümler penceresinin hangisinin odakta olduğuna bağlı olarak değişen yerel menü çubuğuna dair bir rehber.*

Locus, standart bir **yerel menü çubuğu** kullanır — macOS'te ekranın üstünde, Windows'ta ise pencerenin üst kısmında yer alır — ve **bağlama duyarlıdır**: menüler odaklandığınız pencereyi izler. Modelleme penceresine tıklarsanız modelleme menülerini görürsünüz; Düğümler penceresine tıklarsanız çubuk düğüm menülerine geçer.

## Modelleme menüleri

Modelleme penceresi odaktayken menü çubuğu şöyle görünür:

**Uygulama · Dosya · Düzen · Görünüm · Çiz · Yapı · Birleştir · Dönüştür · Seç · Pencere**

Bilinmesi gereken birkaç şey:

- **Dosya yalnızca Modelleme tarafında bulunur.** Kaydetme, açma ve dışa aktarmanın tümü buradan yapılır — Düğümler penceresinde Dosya menüsü yoktur.
- **Uygulama menüsü** ("Locus Studio" menüsü), **Ayarlar…**'ı ve onun hemen altında, vurgu rengi seçici olan **Temalar…**'ı barındırır. Bkz. [Ayarlar](preferences) ve [Temalar](themes).
- **Son Kullanılanı Aç**, Dosya altında, son zamanlarda üzerinde çalıştığınız tasarımlara geri dönmenizi sağlar.
- **Çiz, Yapı ve Birleştir**, çizim ve geometri araçlarını barındırır (noktalar, doğrular, çemberler, yaylar, dikdörtgenler; dikler, orta noktalar, kesişimler; bölgeler, dolgular ve mantıksal işlemler). Çiz menüsü ayrıca [pergel ve cetvel](compass-straightedge) yapı araçlarını da barındırır.
- **Seç**, seçim komutlarını bir araya toplar — Tümünü Seç, Seçimi Kaldır, Ters Seçim ve tür, renk, kaynak ya da yarıçapı paylaşan her şeyi seçmek için "Aynı" alt menüsü.

## Düğümler menüleri

Düğümler penceresi odaktayken çubuk daha kısadır. Önce **Görünüm** menüsü gelir, ardından mevcut düğümleri kategoriye göre gruplayan sekiz **Ekle** menüsü — düğüm grafiğine sürükleyip bıraktığınız yapı taşlarının paleti. Her Ekle menüsü ilgili bir düğüm ailesini bir araya toplar, böylece tek uzun bir liste içinde aramak yerine bir düğümün ne yaptığına göre göz atabilirsiniz.

Bu tarafta Dosya menüsü olmadığından, bir düğüm grafiği kurarken bile kaydetme ve dışa aktarma Modelleme penceresinde kalır — ihtiyacınız olduğunda Modelleme'ye geri tıklamanız yeterli.

## Geri Al ve Yinele

Her iki penceredeki **Düzen menüsü** de Geri Al ve Yinele'yi gösterir ve her öğe etkileyeceği adımı tam olarak adlandırır — örneğin **Grubu Geri Al**, **Taşımayı Geri Al** ya da **Düğüm Eklemeyi Yinele**. Bu ad çalıştıkça güncellenir, böylece bir şeyi onaylamadan önce neyin geri alınacağını her zaman bilirsiniz.

İki pencere ayrı geçmişler tuttuğundan, Düzen menüsü odaklanılan pencereyi yansıtır. Tuvalde bir şeyi geri alırsanız tuval işini geri alır; düğüm grafiğinde geri alırsanız düğüm grafiği işini geri alır — ikisi asla karışmaz.

O tarafta geri alınacak ya da yinelenecek bir şey kalmadığında menü öğesi grileşir, yani kullanılamayan bir komut bir hatayı değil bir sinyali gösterir.

> [!NOTE]
> Menü çubuğu odaklanılan pencereyi izlediğinden, aynı klavye kısayolu nerede çalıştığına bağlı olarak farklı şeyler yapabilir. Şüpheye düştüğünüzde, hangi pencerenin etkin olduğunu doğrulamak için menü çubuğuna göz atın.

> [!TIP]
> Her menü komutunun yanında gösterilen klavye kısayolları, sürümünüz için geçerli ve yetkili olanlardır — bir kısayolu öğrenmenin ya da doğrulamanın kolay bir yolu.

## Yardım menüsü

Her pencerede, her zaman en sağda olan bir **Yardım** menüsü bulunur. **Yardım ▸ Aç** (ya da **F1**, ya da **⌘?** — ⌘⇧/ — macOS standart Yardım tuşu), uygulamanın tam içinde, bu wiki'nin aranabilir bir kopyası olan yerleşik **çevrimdışı belge görüntüleyicisini** açar; böylece bir tarayıcı ya da bağlantı olmadan bir şeye bakabilirsiniz. Belgelerin dışına işaret eden bağlantılar sistem tarayıcında ya da e-posta istemcinde açılır. Ayrıca bir aracın yardım sayfasına doğrudan atlamak için **herhangi bir araç düğmesine sağ tıklayabilirsiniz**.

## Menüye göre referans

Her Modelleme menüsünün, her komutu simgesiyle birlikte listeleyen ve konuyu ele alan rehbere bağlantı veren kendi sayfası vardır:

[Dosya](menu-file) · [Düzen](menu-edit) · [Görünüm](menu-view) · [Çiz](menu-draw) · [Yapı](menu-construct) · [Birleştir](menu-combine) · [Dönüştür](menu-transform) · [Seç](menu-select) · [Pencere](menu-window)
