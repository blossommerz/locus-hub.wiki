<!-- breadcrumb -->
[Ana Sayfa](Home) › Görsel programlamanın temelleri

‹ Önceki: [Pencere](menu-window) | Sonraki: [Düğüm grafiği nasıl çalışır](overview) ›

# Düğümler Penceresi

<!-- /breadcrumb -->

# Görsel programlamanın temelleri

*Düğüm grafiklerinde yeni misiniz? Buradan başlayın — görsel programlamanın ne olduğu ve Locus'un desen tasarımı için onu neden kullandığı.*

Locus'un yarısı bir **düğüm grafiğidir**: kod yazmak yerine küçük kutuları kablolarla bağlayarak bir tasarım inşa ettiğiniz bir çalışma alanı. Daha önce hiç kullanmadıysanız, bu sayfa nazik giriştir. Burada hiçbir şey programlayabileceğinizi varsaymaz.

## Fikir tek cümlede

**Küçük adımları birbirine kablolayarak bir sonuç yaparsınız** — her kutu tek bir iş yapar ve bir kablo bir kutunun sonucunu bir sonrakine taşır.

Hepsi bu kadar. Yazacak kod, hatırlanacak sözdizimi yok. İstediğiniz parçaları yerleştirir ve aralarına bağlantılar çizersiniz, bitmiş zincir *sizin programınızdır*.

## Düğümler, kablolar ve akış

<p align="center"><a href="../images/tr/diagrams/visual-programming-graph.png"><img src="../images/tr/diagrams/visual-programming-graph.png" width="100%" alt="Soldan sağa okunan küçük bir düğüm grafiği: 5'e ayarlı bir Tekrar kaydırıcısı, bir Dizi düğümünün Adet X ve Adet Y girişlerini besliyor; bir Kare, Dizi'nin Geometri girişini besliyor; Dizi bir Desen önizlemesine çıkış veriyor"></a></p>

Neredeyse her şeyi üç kelime kapsar:

- Bir **düğüm**, tek bir iş yapan bir kutudur — bir sayı yapmak, bir çember çizmek, bir şekli döndürmek, şeyleri bir listede toplamak. Solunda **girişleri**, sağında **çıkışları** vardır.
- Bir **kablo**, bir değeri bir düğümün çıkışından başka bir düğümün girişine taşır. Veri **soldan sağa** akar, ayarladığınız kaynaklardan bitmiş sonuca doğru.
- Bütün düzenleme bir **düğüm grafiğidir** — tarifiniz. Küçük bir montaj hattı gibi okunur: ham değerler soldan girer ve yol boyunca her düğüm, bitmiş geometri sağdan çıkana kadar onları dönüştürür.

Akış her zaman yalnızca ileriye gittiği için — hiçbir şey kendi üzerine geri dönmez — bir tasarımı her zaman kaynaklarından sonucuna doğru okuyarak izleyebilirsiniz.

*Dört kutuda bütün bir tasarım, soldan sağa okunur: **Tekrar** kaydırıcısı kaç kopya olacağını ayarlar, **Kare** motiftir, **Dizi** onu bir ızgaraya tekrarlar ve **Desen** sonucu gösterir. Kaydırıcıyı değiştirin ve ızgara yeniden çizilir.*

## Canlı güncellenir

Düğüm grafiği **her zaman çalışır**. Bir "çalıştır" düğmesi ve bekleme yoktur: herhangi bir yerde bir değeri değiştirin, ona bağımlı olan her şey anında yeniden hesaplanır. Bir kaydırıcıyı sürükleyin ve yönlendirdiği desen izlerken yeniden çizilir.

> [!TIP]
> Bir **elektronik tablo** kullandıysanız, temel fikri zaten biliyorsunuz. Diğer hücreleri toplayan bir hücre, onlardan birini değiştirdiğiniz anda güncellenir — siz *girişleri* düzenlersiniz, sonuçlar peşinden gelir. Bir düğüm grafiği aynı ilkedir, bir ızgara yerine kutular ve kablolar olarak çizilmiş.

## Desenler neden bu şekilde inşa edilir

Desen tasarımı, varyasyonla tekrardır ve bu tam olarak bir düğüm grafiğinin iyi olduğu şeydir. Bir motifi bir simetri düğümüne kabloladığınızda bütün tekrarlayan alanı elde edersiniz; sayıya bir kaydırıcı koyun ve dört kopyadan dört yüz kopyaya kadar çevirebilir, tüm süre boyunca güncellenmesini izleyebilirsiniz. *Kuralı* tarif edersiniz ve düğüm grafiği onun her örneğini üretir — böylece bir tasarımı keşfetmek, herhangi bir şeyi yeniden çizmek yerine birkaç değeri dürtmek meselesi olur.

Locus'un düğüm grafiğini elle-çizim tarafıyla eşleştirmesinin nedeni budur. Tipik olarak **bir motifi yapıyla çizer** sonra **düğüm grafiğinde tekrarlar ve değiştirirsiniz** — çizim saf şekildir, düğüm grafiği onu çoğaltan makinedir. İki yarının nasıl bir araya geldiği için bkz. [Temel kavramlar](core-concepts).

## Sırada nereye gidilir

- **[Düğüm grafiği nasıl çalışır](overview)** — düğümler, soketler, kablolar ve canlı hesaplama daha ayrıntılı
- **[Soketler ve kablolar](sockets-and-wires)** — renk ve kalınlığın bir kablonun ne taşıdığını nasıl söylediği
- **[Düğüm ekleme ve bağlama](adding-nodes)** — düğümleri hızlıca yerleştirme ve kablolama
- **[İlk desenin](first-pattern)** — kısa, baştan sona bir yürüyüş
