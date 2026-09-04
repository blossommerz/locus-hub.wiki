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

Locus, **Yeni**, **Aç**, bir pencereyi kapatma veya uygulamadan çıkma (**⌘Q**) işlemlerinin kaydedilmemiş çalışmayı asla sessizce atmasına izin vermez — her biri, mevcut tasarımda kaydedilmemiş değişiklikler varsa önce durur ve sorar:

- **Yeni**, tam **Kaydet / At / İptal** seçeneğini sunar: **Kaydet** önce çalışmanızı yazar, **At** kaydetmeden tasarımı temizler ve **İptal** geri çekilip her şeyi olduğu gibi bırakır.
- **Aç** daha basit bir evet/hayır sorar — kaydedilmemiş değişiklikleri atıp devam edin ya da iptal edip mevcut tasarımda kalın — çünkü onların üzerine farklı bir dosya yükleyeceksiniz.
- Bir pencereyi kapatmak veya uygulamadan çıkmak da yukarıda açıklanan tam **Kaydet / At / İptal** istemini çalıştırır.

Ayrık Düğümler penceresinde (kendine ait kaydedilecek bir dosyası olmayan), **Yeni** sade bir atma onayına döner — tam Kaydet seçeneği belgeye sahip olan Modelleme/ana pencerede yaşar.

## Dosya işlemleri geri alma yığınını kirletmez

Yeni bir tasarıma başlamak veya birini açmak, geri alma geçmişine eklemek yerine onu sıfırlar — böylece bir Aç veya Yeni'den sonra **Geri al**, asla *önceki* tasarıma kısmen geri dönmez. Açtığınız her dosya, hem Modelleme hem de Düğümler geri alma geçmişlerinde temiz bir sayfayla başlar.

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
