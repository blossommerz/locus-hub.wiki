<!-- breadcrumb -->
[Ana Sayfa](Home) › Kaydetme ve açma

‹ Önceki: [.locus dosyası](locus-format) | Sonraki: [SVG dışa aktarma](export-svg) ›

# Kaydetme, Dışa Aktarma ve Dosyalar

<!-- /breadcrumb -->

# Kaydetme ve açma

*Dosya menüsünden Locus tasarımları oluşturun, açın, kaydedin ve birleştirin.*

Tüm dosya komutları pencerenin Modelleme tarafındaki **Dosya menüsü**nde yaşar. Oradan yeni tasarımlara başlar, eskilerini yeniden açar, çalışmanızı kaydeder ve başka bir tasarımı düzenlemekte olduğuna çekersiniz.

## Temeller

- **Yeni** (**⌘N**) — yeni, boş bir tasarıma başlayın.
- **Aç** (**⌘O**) — mevcut bir `.locus` tasarımını yükleyin.
- **Kaydet** (**⌘S**) — mevcut tasarımınızı dosyasına olduğu yere geri yazın.
- **Farklı kaydet** (**⇧⌘S**) — orijinali dokunulmamış bırakarak yeni bir isim altında bir kopya yazın.

Masaüstü uygulamasında bunlar standart yerel dosya panellerini açar — macOS'ta Finder, Windows'ta Dosya Gezgini — böylece kaydetme ve açma her program gibi hisseder: klasörü ve ismi diskinin herhangi bir yerinde kendiniz seçersiniz.

## Kaydedilmemiş değişiklikler koruması

Mevcut tasarımda kaydedilmemiş değişiklikler varken bir pencereyi kapatırsanız veya uygulamadan çıkarsanız (**⌘Q**), Locus durur ve önce sorar — bir **Kaydet / At / İptal** istemi. **Kaydet** kapatmadan önce çalışmanızı yazar, **At** kaydetmeden kapatır ve **İptal** hiçbir şeyin kaybolmaması için geri çekilir. Kaçamak bir tuş vuruşuna asla değişiklik kaybetmezsiniz.

## Otomatik kaydetme ve kurtarma

Locus, bir şeylerin ters gittiği zamanlar için arka planda bir güvenlik ağı tutar. Belirli aralıklarla mevcut çalışmanızın bir **kurtarma anlık görüntüsünü** bir kenara yazar. Bu anlık görüntü gerçek `.locus` dosyanıza **dokunmaz** — siz çalışırken sessizce alınan ayrı bir yedektir, böylece kayıtlı dosyanız yalnızca *siz* kaydettiğinizde değişir.

Anlık görüntünün ne sıklıkla alındığı Ayarlar'daki **otomatik kaydetme aralığı** tercihiyle belirlenir, varsayılan olarak **120 saniye**. Bkz. [Tercihler](preferences). Otomatik kaydetme **lisanslı bir özelliktir** — Locus kopyanız lisanslıyken çalışır.

Uygulama beklenmedik şekilde çıkarsa veya çökerse, **bir sonraki başlatma** kurtarılan çalışmayı geri yüklemenizi ister, böylece bir elektrik kesintisi veya donmuş bir oturum size son birkaç dakikaya mal olmaz.

> [!IMPORTANT]
> Kurtarma bir güvenlik ağıdır, kaydetmenin yerine geçmez. Anlık görüntü yalnızca bir çökmeden sonra ve yalnızca özellik lisanslı ve çalışıyorken yardımcı olur — çalışırken **⌘S** ile kaydetmeye devam edin.

## Son Kullanılanı Aç

Dosya menüsü, son açtığınız tasarımların, en yenisi ilk olmak üzere, bir **Son Kullanılanı Aç** listesini tutar. Neredeyse kaydedildikleri her yerde bulan, kaldığınız yere geri dönmenin en hızlı yoludur.

## Ekle — başka bir tasarımı birleştirmek

**Dosya ▸ Ekle…**, kaydedilmiş başka bir `.locus` tasarımının içeriğini, onun yerine geçmek yerine zaten açık olan belgenin *içine* getirir. Gelen tasarım, dosyanın adını taşıyan kendi grubuna sarılmış olarak gelir, böylece bir birim olarak düzenli ve taşınması/silinmesi kolay kalır.

Bilinmesi gereken birkaç şey:

- Elle çizilmiş, nokta tabanlı geometri **canlı ve düzenlenebilir** olarak gelir — ayarlamaya devam edebilirsiniz.
- Düğüm-üretimli geometri **mevcut şekliyle donmuş** olarak gelir — diğer tasarımın düğüm grafiği içe aktarılmaz, yalnızca ortaya çıkan geometri (tıpkı bir SVG içe aktarmanın bir tarif değil, dış hatları getirmesi gibi).
- Gelen isimlerden herhangi biri zaten sahip olduğunuz nesnelerle çakışırsa, eklenen tasarımın tamamı hiçbir şeyin çakışmaması için tek bir sayı soneki alır — mevcut çalışmanız asla yeniden adlandırılmaz veya rahatsız edilmez.

Ekleme tek bir geri alma adımıdır ve indiğinde yeni grup seçilidir, böylece hemen yeniden konumlandırabilirsiniz.

> [!TIP]
> Ekle, parçalardan bir bileşik inşa etmenin yoludur — daha önce kaydettiğiniz bir motifi çekin ve mevcut yapınızın yanına yerleştirin. [SVG çalışması içe aktarmanın](import) `.locus` karşılığıdır.

## Tarayıcı geliştirme sürümünde

Locus'u masaüstü uygulaması yerine bir tarayıcıda çalıştırıyorsanız, yerel dosya panelleri yoktur. Bunun yerine uygulama yerel bir proje klasörüne kaydeder ve kaydedilmiş tasarımlarınızı Dosya menüsünde isimle listeler, burada Kaydet, Yeni ve Aç o listeden çalışır. Ekle de aynı şekilde çalışır, Aç'ın yanında kendi listesiyle.

## İlgili

- [.locus dosyası](locus-format)
- [Çalışma içe aktarmak](import)
