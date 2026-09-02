<!-- breadcrumb -->
[Ana Sayfa](Home) › Temizleme

‹ Önceki: [Bölgeler ve mantıksal işlemler](regions-booleans) | Sonraki: [Kaynaklama ve dikişler](weld-seams) ›

# Modelleme — Düzenleme

<!-- /breadcrumb -->

# Temizleme

*Ofsetlerin ve mantıksal kırpmaların bir sınır boyunca bıraktığı iğneleri, çıkıntıları ve kıymıkları kaldırın.*

Bir motifi ofsetleyip sonra bir kenarlığa kırparak yoğun bir desen inşa ettiğinizde, sınır ufak kusurlar alabilir — kıl inceliğinde bıyıklar, iğne benzeri çıkıntılar ve neredeyse sıfır alanlı kıymıklar. Temizle, şeklin sağlam dolması ve temiz dışa aktarılması için bunları temizler.

## Bu izler nereden gelir

Orijinal çiziminde değildirler — işlemlerin garip açılarda buluştuğu yerde doğarlar.

- **Yuvarlak bir Ofset**'i izleyen neredeyse teğet bir mantıksal kırpma klasik durumdur: her bant ucunda ofset kenarı köşeyi biraz geçer ve kısa bir çıkıntı onun üzerinden geri döner. Bu bir **aşırı-geçiş iğnesi**dir.
- İki kenarın neredeyse ama tam olmadan buluştuğu bir birleşim bir **bıyık** bırakır — oturması gereken çizgiden bir kıl payı sapan bir köşe.
- Bir şekli bir kıymığa indiren bir kırpma bir **kıymık** bırakır — gerçek bir dış hattı olan ama neredeyse hiç alanı olmayan bir kontur.

Olduğu gibi bırakıldığında bunlar görünür dikenler oluşturur ve daha kötüsü, tam kapanmamış bir sınır bırakabilir — bu da bir dolgunun şekli doldurmak yerine tamamen atlamasına neden olur. Çıktıda bu, hiç dolmayan pullar veya bantlar olarak ortaya çıkar, bu yüzden dışa aktarmadan önce temizlemeye değer.

## Temizle ne yapar

Temizle, her kapalı kontur üzerinden bir dizi geçiş çalıştırır. Her birini bağımsız olarak açıp kapatabilir ve duyarlılığını ayarlayabilirsiniz.

- **Noktaları Kaynakla**, toleransın içinde oturan birleşim köşelerini tek bir paylaşılan noktaya yapıştırır, hiçliğe çöken her kenarı düşürür. Yay uç noktaları kendi merkezleri ve yarıçapları etrafında yeniden oturtulur, böylece bir yay gerçek bir yay olarak kalır.
- **Çıkıntıları Kaldır**, iki kenarın yön değiştirdiği bir birleşimi bulur — gerçek bir köşe asla kendi üzerine geri dönmez. Kısa bir bıyık düz bir köprü olur; bir aşırı-geçiş iğnesi tek bir paylaşılan köşeye yeniden oturtulur ve çıkıntı düşürülür, köşeyi kare hâle getirir.
- **Min Alan**, gerçek alanı (yaylar hesaba katılarak, yalnızca köşelerle değil) belirlediğiniz eşiğin altına düşen her kapalı konturu düşürür — meşru ince bantlara dokunmadan kıymıkları temizleyen budur.
- **Uçları Körelt**, gerçekten keskin bir tepeyi düz bir başlığa pahlar. **Varsayılan olarak kapalıdır** ve nadiren gereklidir — özellikle keskin uçların köreltilmesini istemediğiniz sürece kapalı bırakın.
- Son bir geçiş, mikro bir doğru parçasıyla **kalan herhangi bir boşluğu kapatır**, böylece her kontur su geçirmez çıkar — bu da yalnızca basit kurallar altında değil, herhangi bir dolgu kuralı altında sağlam dolmasını sağlayan şeydir.

Geçişler bu sırayla çalışır, böylece bir kaynak, çıkıntı kaldırma köşeleri yeniden oturtmadan önce birleşimleri düzenler ve Min Alan kalanı temizler.

> [!TIP]
> Varsayılanlarla başlayın — Noktaları Kaynakla, Çıkıntıları Kaldır ve Min Alan açık, Uçları Körelt kapalı. Bu kombinasyon ofset-sonra-kırp durumunu ele alır. Belirli bir kusur hayatta kalırsa veya meşru bir ayrıntı yenirse tolerans ve alan değerlerine yalnızca o zaman başvurun.

> [!CAUTION]
> **Sürüme karşı doğrula**
> Min Alan, tüm küçük konturları alana göre kaldırır — çok yüksek ayarlarsanız tutmak istediğiniz küçük desen öğelerini düşürebilir. Kademeli olarak yükseltin ve ne kaybolduğunu izleyin.

## İlgili bir komut: Çakışan Noktaları Birleştir

Kusur temizliğinden ayrı olarak, üst üste oturan noktaları birleştirip onlara referans veren her şeyi yeniden noktalayan bir **Temizle: Çakışan Noktaları Birleştir** komutu vardır. Bir şekli bozacak herhangi bir birleştirmeyi atlar (bir doğru parçasını sıfır uzunluğa çökertmek veya bir çemberin merkezini çemberle kaynaştırmak), bu yüzden dağınık yinelenen noktalar biriktirmiş bir yapı üzerinde çalıştırmak güvenlidir.
