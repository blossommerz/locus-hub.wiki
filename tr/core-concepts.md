<!-- breadcrumb -->
[Ana Sayfa](Home) › Temel kavramlar

‹ Önceki: [Lisanslama ve etkinleştirme](licensing) | Sonraki: [Arayüz turu](interface-tour) ›

# Başlarken

<!-- /breadcrumb -->

# Temel kavramlar

*Kılavuzun geri kalanının varsaydığı fikirler — yapı ile düğüm grafiği, tam geometri, çağrışımsallık ve pergel-cetvel yasası.*

Locus'taki her şeyin içinden geçen bir avuç fikir vardır. Bunları bir kez anlamak, kılavuzun geri kalanının anlaşılmasını sağlar.

## Yapı ile düğüm grafiği

Locus'un geometri yapmanın **iki yolu** vardır ve birbirlerini tamamlarlar:

- **Yapı** (Modelleme penceresi) — nesneleri elle, her biri diğerlerine göre tanımlanmış olarak inşa edersiniz: iki noktanın orta noktası, bir çembere teğet, iki doğrunun kesişimi. Doğrudan ve görseldir.
- **Düğüm grafiği** (Düğümler penceresi) — geometriyi düğümler arasında bir veri akışı olarak tanımlarsınız. Parametrik ve tekrarlanabilirdir: tek bir kaydırıcı yüz kopyayı sürebilir.

Hiçbiri diğerinin yerini almaz. Genellikle **bir motifi yapı yoluyla çizer** ve sonra **düğüm grafiğinde tekrarlayıp çeşitlendirirsiniz**.

<p align="center"><a href="../images/tr/diagrams/two-ways.png"><img src="../images/tr/diagrams/two-ways.png" width="100%" alt="Yan yana iki panel. Solda, Modelleme penceresi: bir pergel-cetvel yapısı — A ve B noktaları, aralarındaki doğru parçası, kesişen iki pergel yayı ve orta noktalarından geçen orta dikme, elle inşa edilmiş. Sağda, Düğümler penceresi: küçük bir düğüm grafiği, bir Döndür düğümüne kablolanmış bir Doğru Parçası düğümü, geometriyi bir veri akışı olarak tanımlıyor."></a></p>

## Renk türünü söyler

Locus her **veri türünü** renk koduna bağlar ve aynı renk *baktığınız her yerde* aynı türü ifade eder — böylece palet bir kez oturunca, tüm arayüzü bir bakışta okuyabilirsiniz.

Bu **menülerde** başlar. Bir aracın simgesi *ürettiği şeye* göre tonlanır: nokta araçları mavi, eğri araçları (doğru parçaları, doğrular, çemberler) yeşil, bölge araçları (mantıksal işlemler) turuncudur.

<p align="center"><a href="../images/tr/diagrams/colour-menus.png"><img src="../images/tr/diagrams/colour-menus.png" width="80%" alt="İki açık menü. Çiz'de, Nokta ve Orta Nokta araçları mavi simgelere sahiptir (nokta yaparlar) ve Doğru Parçası, Çember ve Dikdörtgen yeşildir (eğri yaparlar). Birleştir'de, Birleşim, Kesiştir, Fark ve Dolgu hepsi turuncudur (bölge yaparlar)."></a></p>

Bir araç seçin, o renk doğrudan devam eder. Oluşturduğu **düğüm** rengi **başlığında** taşır; çıkış **soketi** aynı renktir; ondan çıkan herhangi bir **kablo** da o renkte çizilir.

<p align="center"><a href="../images/tr/diagrams/colour-headers.png"><img src="../images/tr/diagrams/colour-headers.png" width="88%" alt="Üç mini düğüm. Bir Nokta düğümünün mavi başlığı, mavi yuvarlak çıkış soketi ve mavi kablosu var; bir Doğru Parçası düğümü yeşildir, yeşil üçgen soketi ve yeşil kablosuyla; bir Birleşim düğümü turuncudur, kare soketi ve turuncu kablosuyla — her durumda başlıkta, sokette ve kabloda aynı renk."></a></p>

Yani yeşil bir başlık, yeşil bir soket ve yeşil bir kablo hepsi aynı şeyi söylüyor: *bu bir eğri*. Soketler rengin üzerine bir **şekil** ekler — renk körü güvenli bir yedek — böylece yalnızca renge güvenmeden türleri yine de ayırt edebilirsiniz. Tam palet için [Veri türleri](data-types)'ne bakın, kabloların nasıl okunduğu için [Soketler ve kablolar](sockets-and-wires)'a.

## Her şey çağrışımsaldır

Nesneler nasıl tanımlandıklarını hatırlar. Bir orta dikme belirli bir doğru parçasını ikiye böldüğünü *bilir*; doğru parçasını hareket ettirin, orta dikme de hareket eder. Düğüm grafiğinde, yukarı akıştaki bir değeri değiştirmek aşağı akıştaki her şeyi yeniden değerlendirir. Geometriyi nadiren doğrudan düzenlersiniz — **tanımları** düzenlersiniz, geometri onu izler.

## Tam doğrular ve yaylar

Tüm geometri **analitiktir** — eğrilermiş gibi davranan çoklu doğrular değil, arkasında tam matematik olan gerçek doğrular ve yaylar. Mantıksal işlem çekirdeği (birleşim / kesişim / fark) **gerçek yaylar** döndürür, böylece yollar pürüzsüz kalır ve köşeler her yakınlaştırmada temiz buluşur.

## Pergel-cetvel yasası

Modelleme tuvali tek bir tasarım yasasını izler:

> Yapıda bir **pergel ve cetvelin** yapamayacağı hiçbir şey yok.

Bir açı yazmak yok, iletki yok, sayısal olarak yerleştirilmiş köşeler yok. Bu, yapıları dürüst ve desen işi için tam tutan kasıtlı bir kısıtlamadır.

> [!NOTE]
> **Düğüm grafiği parametrik bir katmandır**
> Pergel-cetvel yasası **yapı** tuvalini yönetir. **Düğüm grafiği** kasıtlı olarak daha ileri giden parametrik bir katmandır — ofsetler, mantıksal işlemler, keyfi açılı döndürme ve diziler, ızgaralar, görüntü güdümlü alanlar. Tuvali saf yapı, düğüm grafiğini onu tekrarlayıp çeşitlendiren makine olarak düşün.

## Birimler

Locus içeride milimetre cinsinden çalışır — bitmiş parçanın gerçek dünya boyutu. Ölçümler ortaya çıktığında, o gerçek dünya ölçeğindedir.

## Köprü

<p align="center"><a href="../images/tr/diagrams/realize-reference-bridge.png"><img src="../images/tr/diagrams/realize-reference-bridge.png" width="100%" alt="Modelleme | Düğümler bölünmesi boyunca veri akışı: Modelleme penceresindeki çizilmiş bir nesne bir Referans düğümü tarafından düğüm grafiğine çekilir (canlı bir işaretçi, model → düğüm grafiği), düğüm işlemlerinden geçer ve çıktısı model içine düğüm grafiğinin yönettiği gerçekleştirilmiş geometri olarak geri gönderildiği bir Gerçekleştir düğümüne ulaşır (düğüm grafiği → model). Referans ve Gerçekleştir, pencereler arasındaki iki zıt yönlü köprüdür."></a></p>

İki pencere geometriyi iki düğüm aracılığıyla değiştirir:

- **Referans**, bir model nesnesini alır ve onu düğüm grafiğinin *içine* besler.
- **Gerçekleştir**, düğüm grafiğinin geometrisini alır ve modelde *gerçek* yapar.

İnşa ettiğiniz her şey sonunda bu köprü boyunca akar. Bkz. **[Modelleme ve Düğümleri Köprüleme](realize)**.

## İlgili

- [Topluluk ve destek](community) — soru sorun, çalışmanızı paylaşın ve bir lisans alın.
