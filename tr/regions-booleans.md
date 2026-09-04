<!-- breadcrumb -->
[Ana Sayfa](Home) › Bölgeler ve mantıksal işlemler

‹ Önceki: [Çoğaltma, ayırma ve sahiplik](duplicate-detach) | Sonraki: [Temizle](cleanup) ›

# Modelleme — Düzenleme

<!-- /breadcrumb -->

# Bölgeler ve mantıksal işlemler

*Eğrileri dolu bölgelere dönüştürün ve onları tam birleşim, kesişim ve farkla birleştirin.*

Bir bölge, kapalı, dolu bir şekildir — bir deseni oluşturmak için birleştirdiğiniz, çıkardığınız ve ofsetlediğiniz yapı taşı. Locus bölgeleri tam tutar: bir sınır kavis çizdiğinizde, kesilip biçilmiş bir yaklaşıklık değil, gerçek bir yay olarak kalır.

## Bir bölge oluşturmak

Bir tane yapmanın üç yolu vardır.

- **Noktalardan.** Üç veya daha fazla nokta seçin, Locus çevreledikleri çokgeni doldurur. Bir köşede aynı noktaya üst üste binen iki veya daha fazla gerçek nokta varsa, o köşenin hangisi olduğunu seçebilmeniz için bir seçici belirir — başka yerlerde çakışan bir yığın için kullanılan aynı belirsizlik giderme (bkz. [Noktalar](points#picking-among-stacked-points)). İlk köşenize geri tıklamak döngüyü, hangi tam nokta nesnesini seçtiğinize göre değil, **konuma göre** kapatır, böylece başlangıcı ve bitişi farklı ama çakışan noktalara çözümlense bile bölge güvenilir bir şekilde kapanmaya devam eder.
- **Çevreleyen kenarlardan.** Zaten bir döngüyü kapatan eğrileri seçin ve onları dolu bir bölgeye dönüştürün. Uç noktalar neredeyse dokunuyorsa, Locus sınırın temizce kapanması için onları kaynaklar (bunu yaptığınızda kısa bir onay alırsınız).
- **Kapalı bir alanı doldurarak.** Dolgu'ya (boya kovası) uzanın ve eğrilerin zaten çevrelediği herhangi bir alanın içine tıklayın. Locus çevredeki eğrileri izler, sınırı onlardan keser ve size gerçek bir bölge verir — kesildiği geometriyle birlikte hareket eden ve güncellenen, onu kaldırdığınızda temizce silinen bir bölge. Dolgu, düz doğru parçalarına, yaylara ve çemberlere karşı çalışır, ayrıca **sonsuz doğrulara ve ışınlara** karşı da — üç doğrudan yapılmış bir üçgen, ya da iki doğru parçası ve bir ışın, her biri temiz bir döngüye taşar.

> [!NOTE]
> Dolgu, gerçekten kapalı bir alan gerektirir. Açık alana tıklayın ve hiçbir şey olmaz. Tam olarak bir sınır doğrusunun üzerine tıklamak belirsizdir — bunun yerine bölgenin içine biraz kaydırın.

> [!CAUTION]
> **Sürüme karşı doğrulayın**
> Dolgu henüz bir elips veya eliptik yay sınırına karşı taşamıyor — yalnızca düz kenarlar, dairesel yaylar ve çemberler duvar olarak tanınır.

## Birleşim, Kesişim, Fark

<p align="center"><a href="../images/tr/diagrams/regions-booleans.png"><img src="../images/tr/diagrams/regions-booleans.png" width="100%" alt="Örtüşen iki bölge A ve B, sonra üç mantıksal sonuç — Birleşim (birleşik dış hatları), Kesişim (paylaşılan mercek) ve Fark (A eksi B, bir hilal) — her biri korunan alanı dolu, iki girişi ise kesikli dış hatlar olarak hayalet şeklinde gösteriyor"></a></p>

Üç mantıksal işlem bölgeleri birleştirir ve her sonuç **tam geometri** olarak döner — yaylar yay kalır. Bu, Locus'un kendi analitik mantıksal motorudur, bu yüzden bir çember-ve-yay şekli, çok kenarlı bir çokgene bozulmak yerine işlemi atlatır.

*Her işlem altında aynı iki bölge: **Birleşim** onları tek bir şekilde kaynaştırır, **Kesişim** yalnızca paylaştıkları alanı korur ve **Fark** A eksi B'yi döndürür. Her sonuç panelinde iki giriş de hayalet şeklinde gösterilir, böylece neyin korunduğunu okuyabilirsiniz.*

- **Birleşim** her şeyi tek bir bölgede kaynaklar — tüm girişler, delikler dahil, tek bir dolu şekilde birleşir.
- **Kesişim** yalnızca iki şeklin paylaştığı alanı korur.
- **Fark** çıkarır — ilk şekli geri kalanından eksi olarak döndürür.

### Bir liste boyunca çalışmak

Kesişim ve Fark **liste-farkındadır**, bu da bütün bir deseni tek bir şekle kırpmayı tek bir adım yapar.

- **A** girişi *özne*dir — birçok ayrı bölge tutuyorsa, her biri ayrı ayrı işlenir, böylece A'ya giren on şekillik bir liste, çıkışta ona kadar şekil verir.
- **B** girişi *araç*tır — her özneyi kırpan veya ondan çıkaran tek bir şekil.

Yani bir motif alanının tamamını bir sınıra kırpmak için, alanı A'ya, sınırı B'ye besleyin ve Kesişim'i çalıştırın. A'da tek bir bölge, düz iki-şekilli bir mantıksal işlem gibi davranır.

> [!TIP]
> Fark sıraya bağlıdır — her zaman ilk şekil eksi geri kalanıdır. Bir çıkarma ters veya boş çıkarsa, hangi şeklin özne olduğunu değiştirin.

## Bir bölgeyi ofsetlemek

**Ofset**, bir bölgenin sınırını ayarladığınız bir mesafe kadar büyütür veya küçültür, köşeleri keskin, yuvarlak, pahlı veya açık bırakılmış olarak uzlaştırır. Sıfır ofset şekli değiştirmeden geçirir. Ofset, bir desen dış hattını kesilebilir bir banda dönüştürmenin yoludur ve yukarıdaki mantıksal iş akışıyla doğal olarak eşleşir.

Köşeleri yuvarlatmak ve pahlamak için [Yuvarlatma](node-fillet) ve [Pah](node-chamfer) düğümlerine bakın.
