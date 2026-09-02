<!-- breadcrumb -->
[Ana Sayfa](Home) › Düğüm ekleme ve bağlama

‹ Önceki: [Soketler ve kablolar](sockets-and-wires) | Sonraki: [Kaydırıcılar ve sayı girişleri](sliders) ›

# Düğümler Penceresi

<!-- /breadcrumb -->

# Düğüm ekleme ve bağlama

*Düğümleri menüden veya komut paletinden ekleyin, düğüm grafiği kalabalıklaştığında hızla birbirine bağlayın.*

Bir düğüm yerleştirmenin iki yolu vardır, üstüne bir avuç küçük hareket de düğüm grafiği yoğunlaştığında bağlamayı hızlandırır.

## Ekle menüsü

Ekle menüsü, ilişkili yapı taşlarının bir arada durması için düğümleri sekiz kategoriye ayırır:

- **Giriş** — değer kaynakları (kaydırıcılar, sayılar, anahtarlar, rastgelelik)
- **Veri** — liste ve koleksiyon araçları
- **Nokta** — konumlar ve nokta işleri
- **Eğri** — doğrular ve konturlar
- **Bölge** — dolu alanlar
- **Dönüştür** — taşı, döndür, ölçekle, yansıt
- **Cluster** — yeniden kullanılabilir cluster'lar oluşturmak için giriş ve çıkış düğümleri
- **Köprü** — geometriyi düğüm grafiğinin içine ve dışına taşıyan düğümler

Ne tür bir şey istediğinizi kabaca bilip tam adını bilmediğinizde bir kategoriye göz atın.

## Komut paleti

Hız için komut paletini açın ve yazmaya başlayın. **Her şeyi** arar — her düğümü ve komutu — ve birini yerleştirmeden önce benzer düğümleri ayırt edebilmeniz için her sonucun yanında kısa bir açıklama gösterir. Palet ayrıca **sıranızı öğrenir**: zamanla en çok başvurduğunuz düğümler yukarı yüzer, böylece yaygın seçimlerin önce gelir.

> [!TIP]
> Palete virgülle ayrılmış üç sayı yazmak, arama yapmak yerine bir kaydırıcı oluşturur. Bkz. [Kaydırıcılar ve sayı girişleri](sliders).

> [!TIP]
> **Değer kaynakları için hızlı giriş.** Sade bir sayı yazıp Enter'a basın, bu değeri tutan bir **Sayı** düğümü düşer. Ayrıca **adlandırılmış bir sabit** de yazabilirsiniz — bulanık eşleştirilir, birkaç harf onları bulur — o değere sahip bir Sayı düşürmek için:
>
> - **Matematik:** `pi`, `tau`, `e`, `phi`, `sqrt 2` / `sqrt 3` / `sqrt 5`, `silver` ve `goldenAngle` (137.5°, Döndür'ün kullandığı derecelerle aynı).
> - **Birim dönüşümleri:** [düğüm sayıları her zaman milimetre olduğundan](preferences#the-node-graph-is-always-millimeters), bu sabitler çalışma birimine ve ondan dönüştürür. `intomm` (25.4) ve `mmtoin`, artı `fttomm` / `mmtoft` ve `mtomm` / `mmtom` — ve **alan** sürümleri `sqintosqmm` / `sqmmtosqin` (ve ft/m eşdeğerleri). Bir değeri birimler arasında taşımak için bir ile çarpın: bir Hesap düğümü `değer × mmtoin` yaparsa bir mm uzunluğunu inç cinsinden okur, `alan × sqmmtosqin` mm²'yi in²'ye çevirir. Uygulamaya eklenen yeni birimler dört sabitini otomatik olarak alır.
>
> Çalışılmış örneklerle tam liste [Sabitler ve birim dönüşümleri](constants) sayfasında.

## Düğümleri bağlama

İki düğümü bağlamak için bir **çıkış** soketinden bir **giriş** soketine sürükleyin. Bağlantı yalnızca iki uç uyumlu türlerse gerçekleşir — eşleşen bir tür ya da her şeyi kabul eden bir *herhangi* soketi.

### Bir düğümü bir kablonun üzerine bırakmak

Bir düğümü akışın ortasına eklemek için bağlantıyı kesip yeniden bağlamanız gerekmez. Bir düğümü mevcut bir kablonun üzerine sürükleyin; o kablonun taşıdığı şey için uyumlu bir girişi ve çıkışı varsa, kablo ekleme önizlemesi için kesikli bir hâle ile parlar. Orada bırakın ve Locus bağlantıyı yeni düğümünün **içinden** geçecek şekilde yeniden kablolar — orijinal bağlantı ikiye ayrılır, biri düğüme girer, biri çıkar.

Bitmiş bir zincirin ortasına bir Döndür veya bir Stil bırakmanın hızlı yolu budur.

## Küçük zaman kazandırıcılar

- **Tab**, düzenlediğiniz alanı onaylar ve düğümdeki **bir sonraki düzenlenebilir değere**, metni önceden seçili olarak atlar. Shift+Tab geriye adımlar. Çok alanlı bir düğüm — mesela bir noktanın X'i ve Y'si — fareye dokunmadan doldurulur.
- **Bir düğümün başlığına çift tıklamak** onu yeniden adlandırır. Özel adınız solda oturur; düğümün altta yatan türü sağda daha küçük, daha açık bir metinle kalır, böylece ne olduğunu asla kaybetmezsiniz. Adı temizlemek varsayılana döner.
- **Bir düğüme sağ tıklayın ▸ Yardım**, o düğümün wiki sayfasını uygulama içi belge görüntüleyicide açar — bir düğümden referansına giden en hızlı yol.

> [!NOTE]
> Bir düğümü yeniden adlandırmak yalnızca bir etikettir — düğümün ne yaptığını veya nasıl bağlandığını değiştirmez.
