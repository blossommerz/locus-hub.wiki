<!-- breadcrumb -->
[Ana Sayfa](Home) › Dönüştürme araçları

‹ Önceki: [Nesne seçmek](selection) | Sonraki: [Çoğaltma, ayırma ve sahiplik](duplicate-detach) ›

# Modelleme — Düzenleme

<!-- /breadcrumb -->

# Dönüştürme araçları

*Bütün nesneleri canlı yapılar olarak taşıyın, döndürün, ölçekleyin ve yansıtın — böylece kaynağı düzenlemek sonucu günceller.*

## Dönüştür menüsü

<p align="center"><a href="../images/tr/diagrams/transform-tools.png"><img src="../images/tr/diagrams/transform-tools.png" width="100%" alt="Dört tuval dönüştürme aracı, her biri L-şekilli bir motif üzerinde. Taşı: kaynağın bir vektör boyunca sürüklenip taşınmış bir kopyaya dönüşmesi. Ölçek: bir merkezden projeksiyon ışınları boyunca büyütülmüş, yeniden boyutlandırılmış bir kopya. Döndür: 9 yönündeki orijinalin bir merkez etrafında saat yönünde süpürülüp döndürülmüş bir kopyaya dönüşmesi. Simetri: bir ayna doğrusuna göre yansıtılmış, elliği çevrilmiş bir kopya. Her birinde kaynak nötr, sonuç vurgulu ve aracın kontrolü (vektör, merkez, yay, eksen) gri."></a></p>

Dönüştür menüsü, bir nesneyi doğrudan tuvalde yeniden şekillendirmenin dört yolunu tutar:
**Taşı**, **Ölçek**, **Döndür** ve **Simetri** (yansıt). Her biri mevcut
bir nesneyi — veya bütün bir grubu — alır ve canlı, aynı türden bir sonuç üretir.

Dönüştürmeden önce, üzerinde çalışmak istediğiniz noktaları seçin. Önce **Kökleri
Seç**'i çalıştırmak olağan kurulumdur: temel noktaları yakalar, böylece
üstüne inşa edilen her şey bağlı kalırken bütün yapı birlikte hareket eder. Bkz.
[Nesne seçmek](selection).

### Taşı, Ölçek, Döndür

Bu üçü bir etkileşimi paylaşır. Etrafında çalışacağınız bir **merkez** seçersiniz,
sonra bir **referans** noktası, sonra bir **tutamaç** sürüklersiniz:

- **Taşı** — sürüklediğiniz miktar kadar seçimi kaydırır, yeniden boyutlandırma
  veya çevirme yok.
- **Ölçek** — merkez etrafında yeniden boyutlandırır; tutamacın merkezden ne
  kadar uzakta olduğu referansa göre çarpanı belirler.
- **Döndür** — referans ile tutamaç arasındaki açı kadar merkez etrafında döner.

Ayrıca tam değerler de yazabilirsiniz. Akış sırasında bir sayı tuşuna basarak bir
değer kutusu açın — ölçek için bir çarpan, döndürme için derece veya taşıma için
bir ofset — ve onu tam olarak uygulayın.

> [!NOTE]
> Döndürme, ekranda **pozitif dereceleri saat yönü** olarak sayar.

Sürüklerken, Locus işlem için geri bildirim çizer: ölçek için bir çember ve
doğru, döndürme için ışınlar ve bir yay, taşıma için bir vektör. Referans ve
tutamaç tıklamaları kesişimlere ve yakındaki eğrilere yapışır.

### Simetri (yansıt)

Simetri, bütün bir nesneyi bir eksene göre aynı türden **canlı bir ayna
görüntüsüne** yansıtır — doğru parçaları doğru parçası kalır, yaylar yay kalır,
çemberler yarıçaplarını korur ve gruplar üyelerini yansıtır. Bir seçim
komutudur: yansıtılacak nesne(ler)i artı simetri ekseni olarak kullanılacak bir
doğru, doğru parçası veya ışın seçin, sonra Simetri'yi çalıştırın. Tek bir sonsuz
doğru seçiliyse, o eksen olur; aksi halde en son seçtiğiniz doğru kullanılır.

## Bunlar ilişkisel yapılardır

<p align="center"><a href="../images/tr/diagrams/transform-assoc.png"><img src="../images/tr/diagrams/transform-assoc.png" width="90%" alt="Canlı bir yapı olarak bir simetri. Önce: bir orijinal L ve onun eksene göre yansıma kopyası. Orijinali düzenledikten sonra — dikey çıkıntısı iki kat uzun çizilmiş — yansıma kopyası otomatik olarak eşleşmek için güncellenir. Kopya kaynağı izler."></a></p>

Dönüştür menüsü hakkında önemli olan şey: her sonuç **kaynağına bağlı**
kalır. Geri dönüp orijinali taşırsanız, yeniden boyutlandırırsanız veya
düzenlerseniz, dönüştürülmüş kopya eşleşmek için otomatik olarak güncellenir.
Kaynağı (veya bir simetri için ekseni) silin ve sonuç onunla birlikte gider. Bu,
onları tek seferlik düzenlemeler değil gerçek yapılar yapan şeydir.

> [!TIP]
> Bağlantı canlı olduğu için, bir motifi taslak halinde çizebilir, onu yansıtabilir
> veya dizebilir, sonra orijinali geliştirmeye devam edebilirsiniz — bütün düzenleme
> peşinden gelir.

## Düğüm-grafiği dizileriyle aynı değil

Bu yapı dönüştürmelerini, bir ızgara üzerinde birçok kopya basan düğüm
grafiğindeki dizi düğümleriyle karıştırmayın:

- **Dizi** — düz bir ortogonal ızgara: X ve Y'de bir adet ve boşluk.
- **Dizi: Yönlü** — düz sıralar ve sütunlar yerine iki keyfi yön boyunca
  döşer, kesme, eğik, altıgen veya merkezlenmiş kafesler için. Ayrıca eğik bir
  kafesin yatmasını önlemek için bir **Düzelt** seçeneği sunar, böylece genel
  blok dikdörtgene eğilimliyken her hücre yine de tam olarak kafese iner.

Belirli bir nesneyi taşımak veya yansıtmak ve düzenlemelerin peşinden gelmesini
istediğinizde Dönüştür menüsüne, bir tekrar alanı istediğinizde dizi düğümlerine
uzanın. Diziler için [düğüm kütüphanesine](node-library) bakın.
