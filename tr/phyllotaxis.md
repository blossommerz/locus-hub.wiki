<!-- breadcrumb -->
[Ana Sayfa](Home) › Phyllotaxis — bir ayçiçeği saçılımı

‹ Önceki: [Rastgele döşeme sistemi](random-tiler) | Sonraki: [Yarım ton hattı](pipeline) ›

# Desenler ve Simetri

<!-- /breadcrumb -->

# Phyllotaxis — bir ayçiçeği saçılımı

*Kısa, uygulamalı bir tarif — tamamen düğüm grafiği tarafından yönlendirilen bir spiral üzerine yüzlerce nokta yerleştirin.*

<p align="center"><a href="../images/tr/diagrams/const-golden-angle.png"><img src="../images/tr/diagrams/const-golden-angle.png" width="100%" alt="Bir phyllotaxis ayçiçeği saçılımı: yarıçapı indeksin kare köküyle büyüyen, ardışık 137,5° dönüşlerle yerleştirilmiş noktalar"></a></p>

<p align="center"><a href="../images/tr/diagrams/phyllotaxis-graph.png"><img src="../images/tr/diagrams/phyllotaxis-graph.png" width="100%" alt="Phyllotaxis düğüm grafiği: Seri iki dala besleniyor — biri goldenAngle ile Çarp ile açıları verir; bir 0,5 Kuvvet, ardından spacing ile Çarp yarıçapları verir — ikisi de Nokta: kutupsal'a gider; onun noktaları Yerleştir'e beslenir ve her birine bir motif basar."></a></p>

Bu, bir ayçiçeği başının yaptığı spiraldir — diskin hiçbir yerinde boşluk veya dikiş görünmeyecek kadar düzenli sıkışmış yüzlerce çiçekçik. Bunları elle yerleştirmezsiniz. Kuralı düğüm grafiğinde bir kez tarif edersiniz ve tüm alan ondan kendiliğinden çıkar.

## Spiralin ardındaki kural

Noktaları `0, 1, 2, 3, …` diye numaralandırın ve `i` noktasını, indeksinden hesaplanan iki değer kullanarak yerleştirin:

- **Açı** — `i × goldenAngle`, burada `goldenAngle` **137,50776°**'dir. Her nokta, kendinden öncekinden bir altın dönüş daha ileride oturur. Çiçekçiklerin asla ışınlar halinde hizaya girmemesinin nedeni bu açıdır: hiçbir tam sayı dönüş asla tekrarlanmaz, bu yüzden her yeni nokta kalan en geniş boşluğa düşer.
- **Yarıçap** — `spacing × √i`. Diski **eşit** şekilde sıkıştıran şey kare köküdür. Alan, yarıçapın karesiyle büyür, bu yüzden yarıçapı √i ile adımlamak her ardışık noktaya aynı alan dilimini verir — çiçekçikler merkezden çevreye kadar aynı boyutta kalır.

`goldenAngle` adlandırılmış bir palet sabitidir: rakamları yazmazsınız, adını yazarsınız ve bir Sayı olarak bırakırsınız. Tam palet için bkz. [Sabitler ve birim dönüşümleri](constants).

## Düğüm grafiğinde inşa etmek

Aşağıdakilerin hepsi Düğümler penceresinde gerçekleşir. [Hesap](node-math) düğümü **listeye duyarlıdır** — ona tüm bir liste verin, işlemini her öğeye uygular — bu yüzden tek bir döngü olmadan tüm saçılımı inşa edersiniz.

1. **[Seri](node-series)** — **Adet 400, Başlangıç 0, Adım 1** olarak ayarlayın. Bu, `i` indeks listesidir: tek bir kalın kablo üzerinde `0, 1, 2, … 399` sayıları.
2. **[Hesap](node-math)** **×** olarak ayarlanır, **A = i** ve **B = goldenAngle** ile. Her indeks altın açıyla çarpılır ve **açılar** listesini verir.
3. Yarıçapları iki adımda inşa edin:
   - **[Hesap](node-math)** **^ (kuvvet)** olarak ayarlanır, **A = i** ve **B = 0,5** ile — bu her indeks için √i verir.
   - **[Hesap](node-math)** **×** olarak ayarlanır, **B = spacing** ile (yaklaşık **8**'den başlayın). Bu, √i'yi **yarıçaplar** listesine ölçekler. Hesap listenin üzerinde eşlendiği için, her iki işlem de 400 indeksin tamamında bir kerede çalışır.
4. **[Nokta: kutupsal](node-point-polar)** — **Açı = açılar**, **Yarıçap = yarıçaplar** bağlayın ve **Merkez**'i başlangıç noktasında bırakın. İki listeyi indeks indeks okur ve **nokta listesini** — spiralin kendisini — döndürür.
5. Her birinde bir çiçekçik büyütmek için o noktalara küçük bir motif [Yerleştir](node-place) — ya da **yarıçaplar** listesini bir **[Çember: merkez + yarıçap](node-circle-center-radius)**'a bağlayın (Yarıçap girişi listeye duyarlıdır), böylece her çember çevreye doğru dışarı büyür.
6. Seçip üzerine inşa edebileceğiniz gerçek geometriye hayaletleri pişirmek için **Gerçekleştir**.

## Onunla oynamak

Bir girişi değiştirin ve tüm alan canlı olarak tepki versin:

- **Adet**, diskin ne kadar dolu olduğunu belirler — daha yoğun bir baş için [Seri](node-series)'yi 800'e kadar yükseltin, seyrek bir baş için 100'e kadar indirin.
- **spacing**, çiçekçiklerin ne kadar sıkı paketlendiğini belirler — daha küçük bir değer tüm spirali içeri çeker.
- **goldenAngle** sihirli sayıdır. Onu 137,50776°'den bir derecenin kesri kadar bile oynatın, eşit paketleme görünür kavisli kollara çöker — altın açının tam olarak ne kadar iş yaptığını görmenin iyi bir yolu.

## İlgili

- [Seri](node-series) — tüm saçılımı yönlendiren indeks listesi.
- [Nokta: kutupsal](node-point-polar) — açı-yarıçap çiftlerini noktalara dönüştürür.
- [Hesap](node-math) — açılar ve yarıçaplar için listeye duyarlı aritmetik.
- [Sabitler ve birim dönüşümleri](constants) — `goldenAngle`'ın ve paletin geri kalanının yaşadığı yer.
- [Listeler ve koleksiyonlar](lists-collections) — kalın kablonun tek bir düğüm boyunca tüm bir listeyi nasıl taşıdığı.
