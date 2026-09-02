<!-- breadcrumb -->
[Ana Sayfa](Home) › Katmanlar paneli

‹ Önceki: [Referans görüntüleri](reference-images) | Sonraki: [Dosya](menu-file) ›

# Katmanlar

<!-- /breadcrumb -->

# Katmanlar paneli

*Yapınızdaki her şeyin çalışan listesi — göz atın, seçin, gruplayın, stillendirin, yeniden adlandırın, yeniden sıralayın, kilitleyin, gizleyin ve yeniden tanımlayın.*

Katmanlar paneli, çizdiğiniz her şeyin çalışan listesidir — noktalar, doğru parçaları, çemberler, yaylar, bölgeler ve onları düzenleyen gruplar. Tuvalinizi yansıtır: bir satıra tıklayın, o nesne tuvalde seçilsin; tuvalde bir nesneye tıklayın, satırı yansın. Seçim her iki yönde de akar, bu yüzden panel küçük, üst üste yığılmış veya bir grubun içine sıkıştırılmış şeylere ulaşmanın yoludur.

Başka şeyler içeren herhangi bir satır bir açma oku gösterir — sınır kenarlarını görmek için bir bölgeyi, tanımlayıcı noktalarını görmek için bir çemberi, ya da içeriğini görmek için bir grubu genişletin.

## Bir satırı okumak

<a href="../images/layers-panel/anatomy.png"><img src="../images/layers-panel/anatomy.png" width="100%" alt="Katmanlar panelinin anatomisi: önizlenen düğüm grafiği çıkışlarını listeleyen bir DÜĞÜMLER bölümü (yalnızca görünürlük anahtarı — tür, kilit veya stil yok), sonra MODEL ağacı — bağlı MERKEZ→A ve YARIÇAP→B tanımlayıcı noktalarına genişletilmiş c1 çemberini içeren Grup 1 (altın rol çipleri, dirsek oku, italik bağlı ad), serbest noktalar A ve B, ve c2 ile Doğru Parçası 1'e sahip kilitli Grup 2; altta bir STİL şeridi. 1–13 numaralı açıklamalar arama alanını, DÜĞÜMLER ve MODEL bölüm başlıklarını, açma oklarını, tür simgesi / ad / etiketi, yeniden atanabilir rol çipini, kilidi, görünürlüğü, stil şeridini, seçim izini ve bağlı ortak seçimi kapsayan bir açıklamaya bağlanır."></a>

Her satır bir satıra çok şey sığdırır. Soldan sağa: bir **açma oku** (yalnızca nesne başkalarından inşa edildiğinde), bir **tür simgesi**, nesnenin **adı** ve — sağa doğru — sözcüklerle bir **tür etiketi**: *nokta*, *doğru*, *çember*, *dik* ve benzeri. Etiket ile sağ kenar arasında nesnenin **kilit** ve **göz** denetimleri bulunur. Listeye bir bakış, her nesnenin ne olduğunu ve gerisiyle nasıl ilişkili olduğunu söyler. Kendi yerleştirdiğiniz serbest noktalar, **A** veya **B** gibi sade bir adla en üst düzeyde bulunur.

Bir nesneyi genişletin ve satırları **bağlı olduğu nesneleri** — kaynaklarını — ortaya çıkarır, her biri oynadığı parçayı adlandıran altın bir **rol çipi** ile etiketlenmiş. Bir çember **MERKEZ** ve **YARIÇAP** noktalarını listeler; bir doğru iki noktasını; bir dik, **TABAN** doğrusunu ve **GEÇTİĞİ** noktayı. Burası aynı zamanda bir tanımı yeniden bağladığınız yerdir (aşağıdaki [Bir nesnenin kaynağını yeniden tanımlama](#redefining-an-objects-source) bölümüne bakın).

### Bağlı referanslar — ok ve italik ad

Bu alt satırlardan biri, listede başka bir yerde yaşayan bir nesneye bir **bağlantı** olduğunda — ayrı bir kopya değil, bir işaretçi — küçük bir **dirsek okuyla** çizilir ve adı *italik* olarak ayarlanır. Resimde, çemberin **YARIÇAP**'ı, listenin altına yakın kendi başına da duran aynı **B** noktasıdır; YARIÇAP altındaki italik **B**, o aynı nesneyi işaret eder. Paylaşılan nesneyi bir kez değiştirin, ona her italik referans onu izler. Buna karşılık, bir nesnenin kendi **ev satırı** — gerçekten tanımlandığı yer — adını dik olarak gösterir.

### Bir doğrunun biçimini değiştirme

Doğru türündeki bir nesne, tür etiketinin yakınında bir **DOĞRU** çipi taşır. Doğrunun biçimini değiştirmek için ona tıklayın — örneğin tam bir **Doğru**'dan bir **Işın**'a — ve geri. Değişiklik canlıdır, bu yüzden o doğru üzerine inşa edilen her şey uyum sağlamak için güncellenir.

## Nesneleri ada göre bulma

Panelin üstünde bir arama alanı bulunur. İçine yazın, liste yazdığınızı içeren adı olan nesnelere canlı olarak filtrelenir — büyük/küçük harf önemli değildir. Eşleşmeler vurgulanır ve üst grupları bağlam için görünür kalır, böylece her sonucun ağaçta nerede olduğunu görebilirsiniz. Gömülü eşleşmeler grubu daraltılmış olsa bile yüzeye çıkar ve aramayı temizlediğinizde ağaç kendini geri yükler. Bir sayaç kaç nesnenin eşleştiğini gösterir ve bir × düğmesi alanı temizler.

> [!TIP]
> Tuvalde şu anki tüm eşleşmeleri bir kerede seçmek için Enter'a basın. Zaten seçtiğiniz şeye eşleşmeleri eklemek için ⌘ (ya da Ctrl) tuşunu basılı tutun ve Enter'a basın.

### Seçili olanı ortaya çıkarma

Bu, ters yönde de çalışır: **tuvalde** bir nesne seçin, Katmanlar paneli satırına kayar ve onu ortaya çıkarır — içinde bulunduğu daraltılmış her grubu genişleterek — böylece ekrandaki bir şekilden doğrudan ağaçtaki yerine atlayabilirsiniz.

## Gruplama

Gruplama, geometriyi değiştirmeden paneli düzenler — bir grup yalnızca bir klasördür. Toplamak istediğiniz nesneleri seçin ve ⌘G'ye basın. Bir grubu tekrar ayırmak için, onu seçin ve ⇧⌘G'ye basın; üyeleri yerlerine geri döner ve hiçbir şey kaybolmaz. Satırları sürükleyerek üyeliği de yeniden düzenleyebilirsiniz: bir satırı bir grubun üzerine bırakın, içine dosyalayın; ya da onu en üst düzeye çıkarmak için dışarı sürükleyin.

### Grup kalıtımı

Gruplar ayrıca *yeni* nesnelerin nereye ineceğine de karar verir. Bir grubun içindeki bir şeyi seçip sonra bir çizim aracı başlattığınızda, oluşturduğunuz her şey en üst düzeyde görünmek yerine aynı gruba katılır. Önemli olan aracı seçtiğiniz andaki seçimdir — bir grubun içindeki bir şekli seçin, Çember aracını seçin, sonra bir çember yerleştirin; çember gruba katılır. Seçtiğiniz nesneler farklı gruplarda yaşıyorsa, yeni nesne hepsini içeren en yakın gruba iner; hiçbir grubu paylaşmıyorlarsa, en üst düzeyde kalır.

> [!TIP]
> Yeni bir nesneyi en üst düzeyde istiyorsanız, aracı silahlandırmadan önce seçiminizi temizlemek için boş bir alana tıklayın.

## Öğeleri sıralama ve taşıma

Onu taşımak için bir satırı sürükleyin — ve birkaç satır seçtiyseniz, tüm seçim birlikte hareket eder. Sürüklerken, bırakma çizgileri öğelerin tam olarak nereye ineceğini gösterir: bir satırdan önce veya sonra, ya da bir grubun içine. Öğeleri açık bir grubun içindeki belirli bir yuvaya bırakabilir, ya da onları tamamen en üst düzeye sürükleyebilirsiniz.

Bu listedeki sıra aynı zamanda **çizim sırasıdır**: yığında daha yukarıda bulunan bir öğe, hem dolgusu hem de dış hattıyla altındakilerin üzerine boyanır. Yeniden sıralama, neyin neyi kapladığını denetlemenin yoludur.

## Stillendirme

Bir veya daha fazla nesne seçin ve görünümlerini ayarlamak için panelin altındaki stil şeridini kullanın:

- **Dolgu** — kapalı bir şeklin iç rengi. Renk seçiciyi açmak için örneğe tıklayın (renk tonu ve doygunluk çarkı, açıklık, RGB, HSL, alfa ve hex — hepsi bağlı).
- **Kontur** — dış hat rengi. Doğrular, ışınlar ve hatta noktalar bile, yalnızca kapalı şekiller değil, bir kontur rengi alabilir.
- **Kontur kalınlığı** — dış hat kalınlığı. Hiç dış hat olmaması için sıfıra ayarlayın.
- **Alfa** — saydamlık, gerçek anlamıyla uygulanır: aralığın üstünde tamamen opak, düşürdükçe şeffaf.

Bir grup klasörü kendi stilini taşıyabilir. Bir grubu stillendirin, şu anki her üyeyi damgalar — ve daha sonra gruba katılan her şey o görünümü otomatik olarak devralır.

### Kesik çizgiler

Konturlar kesik çizgili olabilir. **Kesik çizgiler** denetimi hazır ayarlar sunar — Düz, Kesik, Noktalı, Kesik-nokta — artı kendi kesik ve boşluk uzunluklarını milimetre cinsinden ayarladığınız bir Özel seçenek. Bilinmesi gereken iki şey: kesik uzunlukları mutlak milimetredir (kontur kalınlığıyla ölçeklenmezler) ve kesik çizgiler tamamen görseldir. SVG'ye temiz bir şekilde dışa aktarılırlar, ama geometriyi asla etkilemezler — kesişimler, dolgular ve yapışma her zaman altındaki düz eğriyi okur.

> [!NOTE]
> Düğüm grafiği tarafından oluşturulan nesneler burada salt okunurdur — stil şeridi onları düğümleri tarafından stillendirilmiş olarak gösterir. Görünümlerini onları oluşturan düğümde değiştirin.

## Yeniden adlandırma

Yeniden adlandırmak için bir satıra çift tıklayın. O nesne başka bir yerde referans alınıyorsa — örneğin ona geri işaret eden bir düğüm tarafından — ad orada da güncellenir.

## Gizleme ve görünürlük

Her satırda nesneyi gizlemek veya göstermek için bir göz denetimi vardır. Şu anki seçimi Düzen menüsünden ya da ⌘3 ile de gizleyebilirsiniz; gizli nesneleri panelin gözünden geri getirin.

Bir grubu gizlemek, içindeki her şeyi tuvalde gizler — ama her üyenin kendi göster/gizle ayarını değiştirmeden. Bu yüzden grubun gizliğini açtığınızda, öncesinde ne gösteriliyorsa, önceden tek başına gizlediğiniz herhangi bir öğe dahil, tam olarak geri gelir. Bir üye görünür olarak ayarlıysa ama grubu gizliyse, gözü sönük görünür — gizli bir üst öğenin şu anda onu bastırdığının bir hatırlatıcısı.

## Nesneleri kilitleme

Her nesnenin, gözünün hemen solunda bir asma kilidi vardır. Nesneyi kilitlemek için ona tıklayın: kilitli bir nesne taşınamaz, ok tuşlarıyla kaydırılamaz, düzenlenemez veya silinemez. Ayrıca tuvalde erişim dışına düşer — ona tıklamak, üzerine bir seçim kutusu sürüklemek ve Tümünü Seç, hepsi kilitli bir nesneyi atlar, böylece kazara bir düzenlemeye asla karışmaz. Açık bir kelepçe kilidin açık olduğu; kapalı bir kelepçe kilitli olduğu anlamına gelir. Kilitleme, kazara kaydırmadan üzerine inşa etmek istediğiniz bir arka plan çerçevesi veya referans şekli için kullanışlıdır. Birkaç nesne seçtiyseniz, bir asma kilide tıklamak tüm seçimi kilitler veya kilidini açar.

Kilitli bir nesneye tuvalde tıklanamadığından, buradaki Katmanlar panelindeki asma kilidi geri dönüş yoludur — kilidini açmak için satırındaki kapalı kelepçeye tıklayın. Bir şeyi kilitleyip ekranda kavrama yeteneğini kaybettiyseniz, satırını bulun ve kilidi kapatın.

> [!NOTE]
> Düğüm grafiğine ait nesnelerin asma kilidi yoktur — onları düğüm grafiği denetler.

## Grupları genişletme ve daraltma

Başka şeyler içeren herhangi bir satır — bir grup, bir bölge, bir mantıksal sonuç — bir açma oku gösterir. Satır daraltıldığında sağa işaret eder, açıldığında aşağı işaret edecek şekilde döner. O bir düzeyi açmak veya kapatmak için oka tıklayın. Bir grubu ve içine yerleştirilmiş her şeyi tek bir hamlede açmak için, tıklarken Option tuşunu basılı tutun.

## Bir nesnenin kaynağını yeniden tanımlama

Bazı nesneler nasıl tanımlandıklarını değiştirebilir. Bir nesneyi genişletin, tanımlayıcı referanslarını görürsünüz — bir doğru parçasının başlangıç ve bitiş noktaları, bir çemberin merkez ve yarıçap noktası, bir kesişimin iki kaynak nesnesi. Bu referans satırlarından birine çift tıklayın, sonra farklı bir nokta veya nesneye tıklayın; tanım yeni kaynağa değişir. Geometri ve üzerine inşa edilen her şey tek bir geri alma adımında hemen güncellenir.

Bazı nesneler "çift biçimlidir" — birden fazla şekilde tanımlanabilir ve ikisi arasında geçiş yapabilirler. Bir şeklin canlı kalmasının nedeni budur: neyi işaret ettiğini değiştirin, o onu izler.

> [!CAUTION]
> **Sürümle karşılaştırarak doğrulayın**
> Hangi referans satırlarının düzenlenebilir olduğu, nesneye ve nasıl yapıldığına bağlıdır. Düğüm grafiğine ait nesneler burada düzenlenebilir referanslar sunmaz.
