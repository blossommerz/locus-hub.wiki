<!-- breadcrumb -->
[Ana Sayfa](Home) › Kaydırıcılar ve sayı girişleri

‹ Önceki: [Düğüm ekleme ve bağlama](adding-nodes) | Sonraki: [Düğüm grafiğini düzenli tutmak](organizing) ›

# Düğümler Penceresi

<!-- /breadcrumb -->

# Kaydırıcılar ve sayı girişleri

*Kaydırıcılar, sabitler ve aralık kısayoluyla düğüm grafiğine sayılar besleyin.*

Çoğu desen sayılarla yönlendirilir — adetler, açılar, ofsetler. Locus bunları sağlamanın iki yolunu, artı bir kaydırıcının aralığını hızlı ayarlamak için kısayollar sunar.

## Kaydırıcı düğümü

Bir **Kaydırıcı**, ayarlanabilir bir aralığa sahip sürüklenebilir bir değerdir. Bir sayıyı taramak için tutamacını sürükleyin, aşağı akıştaki her şey canlı olarak güncellenir — gözle bir adedi veya bir ofseti ayarlamak için mükemmel. Tek çıkışı istediğiniz kadar girişe dallanabilir, böylece bir kaydırıcı birden fazla düğümü aynı anda yönlendirebilir.

Kaydırıcının değerine çift tıklayın, tam **Değer**i (alan önce odaklanır — bir sayı yazın ve Enter'a basın) ayarladığınız, Min, Maks ve Adım'ıyla birlikte küçük bir paneli açın.

## Sayı düğümü

Bir **Sayı**, en basit kaynaktır: tek çıkışlı, aralığı veya adımlaması olmayan sabit bir sayısal değer. Alanına çift tıklayın ve değeri yazın. Hareket ettirmeyeceğiniz, sürükleyecek bir şey yerine belirlenmiş bir rakam istediğinizde kullanın.

> [!NOTE]
> Birçok düğüm girişi, ayrı bir düğüme gerek kalmadan doğrudan sokete yazılan bir sayıyı kabul eder. Bir değeri düğüm grafiği boyunca *yeniden kullanmak* veya canlı sürüklemek istediğinizde bir Kaydırıcı veya Sayı düğümüne uzanın.

## Bir kaynak kendini adlandırır

Bir Kaydırıcı, Sayı veya Renk'i bir girişe kabloladığınızda, ne yönlendirdiğine göre kendini yeniden adlandırır — bir Izgara'nın **Adet X**'ini besleyen çıplak bir "Kaydırıcı", kendini **Izgara Adet X** olarak yeniden etiketler, böylece kaynaklarla dolu bir düğüm grafiği, aynı "Kaydırıcı" kutularının bir sırası yerine ne *yaptıkları* olarak okunur. Bir düğümün birkaç girişini yönlendirin ve paylaştıkları ismi alır: Adet X ve Adet Y birlikte **Izgara Adet** olarak okunur. Kendiniz yeniden adlandırın ve Locus adına dokunmaz; bağlantıyı kesmek asla yeniden adlandırmaz. (Çıkışı geometri olan kaynaklar oldukları gibi bırakılır.)

## Aralık kısayolu: min, varsayılan, maks

Bir kaydırıcı yerleştirip yapılandırmasını açmak yerine, düğüm aramasına virgülle ayrılmış üç sayı yazın — örneğin `0,0.05,1`. Locus bunları **min, varsayılan, maks** olarak okur ve o aralığa zaten ayarlanmış bir kaydırıcı oluşturur. Kullanıma hazır bir kaydırıcıyı hızla ortaya çıkarmanın en kısa yolu.

**Varsayılan**a yazdığınız ondalık basamak sayısı adımı belirler:

- `0.05` iki ondalık taşır, bu yüzden adım `0.01`
- `5` hiç taşımaz, bu yüzden adım `1`
- `0.050` üç taşır, bu yüzden adım `0.001`

Aralığı ters girerseniz (min maksten büyük) Locus onları değiştirir ve varsayılanı aralığa sıkıştırır.

## Adıma yapış

Bir kaydırıcı yalnızca kendi serisindeki değerlere iner — minimumdan başlayıp adım boyutuyla yukarı çıkarak (min, min + adım, min + 2·adım, ve böyle devam eder). İster sürükleyin, ister bir değer yazın, ister yapılandırma iletişim kutusunda ayarlayın, sonuç gerçek bir seri üyesine yapışır.

Bundan iki şey çıkar:

- **min 1, adım 2** olan bir kaydırıcı 1, 3, 5, 7, 9 üretir — sıfırdan değil *kendi* minimumundan ölçülür.
- Maksimum kendisi seride değilse, kaydırıcı ondan altta kalan en büyük adımda durur. min 1, adım 2, maks 10 ile en fazla **9**'a çıkar, 10'a değil.

> [!TIP]
> N ondalıkla yazılan bir varsayılan her zaman o boyuttaki bir adımla hizalandığından, `min,varsayılan,maks` kısayolu her zaman zaten seride olan bir varsayılan üretir.
