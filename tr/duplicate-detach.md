<!-- breadcrumb -->
[Ana Sayfa](Home) › Çoğaltma, ayırma ve sahiplik

‹ Önceki: [Dönüştürme araçları](transform-tools) | Sonraki: [Bölgeler ve boole işlemleri](regions-booleans) ›

# Modelleme — Düzenleme

<!-- /breadcrumb -->

# Çoğaltma, ayırma ve sahiplik

*Bağımsız bir kopya oluşturun, bir nesneyi yapısından kesin, ve hangi nesnelerin hangilerine ait olduğunu anlayın.*

## Çoğalt

**Çoğalt** (Düzen menüsü, ya da ⌘D — Windows'ta Ctrl+D), seçili nesne veya grubun
**bağımsız bir klonunu** oluşturur. Kopya kendi başına bir şeydir: sınır kenarlarını
orijinalle paylaşmak yerine kendi kenarlarını taşır, böylece bir döşemeye dikiş
ekleme veya düzenleme artık kopyasını değiştirmez ve bir döşemeyi silmek yalnızca
kendi kenarlarını düşürür.

Kopya yine de orijinalle aynı alttaki noktalar üzerinde durur — böylece aynı
kafese iner — ama onu ayrı bir nesne yapan her şey klonlanır. Sonuç, temiz bir üst
düzey ve basit, öngörülebilir silmedir.

<p align="center"><a href="../images/tr/diagrams/duplicate-result.png"><img src="../images/tr/diagrams/duplicate-result.png" width="100%" alt="Solda model: A, B, C noktaları üzerinde bir üçgen ve altına ötelenmiş, D, E, F yeni noktaları üzerindeki bağımsız kopyası. Sağda Katmanlar paneli: iki üst düzey Üçgen bölgesi — orijinal A, B, C noktalarını yuvalıyor, kopya tamamen yeni D, E, F noktalarını yuvalıyor, böylece kopyanın kendi noktaları üzerine inşa edildiğini görebilirsiniz."></a></p>

> [!NOTE]
> Bir kopyanın kendi kenarları olduğu için, kenar başına değişiklikler bir nesne
> ile kopyası arasında seyahat etmez. İkisinin senkronize kalmasını istiyorsanız,
> bunun yerine orijinali dönüştürün — bkz. [Dönüştürme araçları](transform-tools).

### Yalın bir nesne ile bir grup

Çoğalt iki durumu biraz farklı ele alır:

- **Yalın bir nesne** (tek bir çember, bölge, doğru parçası — bir grup değil)
  **tamamen bağımsız** kopyalanır. Tanımlayıcı noktaları da derin kopyalanır ve
  tüm kopya, ekranda sabit küçük bir adımla orijinalden kaydırılır, böylece
  kaynağa dokunmadan herhangi bir yere taşıyabileceğiniz bağımsız bir ötelemedir.
- **Bir grup**, orijinalle **aynı alttaki noktalar** üzerine kopyalanır — aynı
  kafese iner — böylece ikisi paylaşılan nokta ızgarasına kayıtlı kalır.

İkisi de kopyaladıkları geometriye karşı salt okunurdur, bu yüzden çoğaltmak
hiçbir zaman mevcut bir cluster'ı veya kafesi bozmaz.

## Ayır

**Ayır**, bir nesneyi inşa edildiği **yapı soy zincirinden** — oluşturulduğu
noktalar ve adımlar zincirinden — keser. İhtiyaç duyduğu tanımlayıcı noktaları
taze serbest noktalara kopyalar, böylece orijinal iskele nesneyi de beraberinde
götürmeden silinebilir. Bir şekli üzerine inşa edildiği geometriden (örneğin
içe aktarılmış bir SVG üzerinde duran bir yapı) kaldırıp kendi başına
durmasını sağlamanın yolu budur.

<p align="center"><a href="../images/tr/diagrams/detach-result.png"><img src="../images/tr/diagrams/detach-result.png" width="100%" alt="Solda model: köşe noktaları artık sürükleme okları gösteren bir üçgen — hareket etmekte serbest. Sağda Katmanlar paneli, öncesi ve sonrası: öncesinde Üçgen'in üç noktası hesaplanır (yapısı tarafından yönlendirilir); Ayır'dan sonra aynı Üçgen kendi taze üç serbest noktası D, E, F üzerinde durur."></a></p>

Ayır, paylaşılan geometriye karşı dikkatlidir: bir nokta veya kenar seçimin
dışındaki bir şey tarafından da kullanılıyorsa, komşusunu sürüklemek yerine o
parçayı kopyalar. Bir döşemeyi ayırmak yanındaki bir ikizini asla bozmaz.

## Sade dille nesne sahipliği

Locus'ta nesneler başka nesnelere **sahip** olabilir. Sahip olunan bir nesne,
Katmanlar panelinde sahibinin altında yuvalanır, onunla birlikte seyahat eder
ve sahibi kaldırıldığında kaldırılır. Örneğin bir bölge, kendi sınır kenarlarına
sahiptir — ona aittirler, altında yaşarlar ve onunla birlikte kaybolurlar.

- **Bağımsız** nesneler doğrudan sizin yaptığınız nesnelerdir. Üst düzeyde
  otururlar ve kendi başlarına dururlar.
- **Sahip olunan** nesneler bir ebeveyne aittir ve altında yuvalanır.

Çoğalt ve Ayır ikisi de sahiplikle ilgilidir: Çoğalt bir kopyaya **kendi**
kenarlarını verir (paylaşmak yerine), Ayır ise bir nesneyi üzerine inşa
edildiği şeyden özgürleştirerek bağımsız hale getirir.

## Ayır ile Pişir

Bunlar kulağa benzer geliyor ama farklı bağları keser:

- **Ayır**, bir nesneyi **yapısından** — çizildiği noktalar ve adımlardan — koparır.
- **Pişir**, bir sonucu **düğüm grafiğinden** koparır — düğümler tarafından üretilen
  geometriyi serbest, elle düzenlenebilir yapı geometrisine dönüştürür.

Nesneniz düğüm grafiğinden çıktıysa ve onu elle düzenlemek istiyorsanız, bu Ayır
değil, Pişir'dir. Bkz. [Pişir](bake).
