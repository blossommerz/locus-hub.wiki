<!-- breadcrumb -->
[Ana Sayfa](Home) › 17 duvar kağıdı grubu

‹ Önceki: [İki-pencere modu](two-window) | Sonraki: [Eğik kafes](oblique-lattice) ›

# Desenler ve Simetri

<!-- /breadcrumb -->

# 17 duvar kağıdı grubu

*Locus'un 17 tekrarlayan-desen simetri türünü, bir motif beslediğiniz hazır cluster ön ayarları olarak nasıl gönderdiği.*

Düz bir yüzey boyunca tekrarlayan herhangi bir desen — bir karo, bir tekstil, bir kolye yüzü — tam olarak **17 simetri türünden** birine aittir. Matematikçiler bunlara duvar kağıdı grupları der. Bunlar eksiksiz kümedir: dünyadaki her kenar-kenara tekrarlayan 2B desen, ne kadar süslü olursa olsun, bu 17 ayna, dönme ve kayma iskeletinden biri üzerine inşa edilir. Gruplarla çalışmayı öğrenin ve herhangi bir tekrarlayan tasarımı deneme yanılma yerine kasıtlı olarak yeniden üretebilir, değiştirebilir veya icat edebilirsiniz.

Bu sayfalar boyunca kullanılan kısa kodlar — `p4m`, `cmm`, `p6m` — bu gruplar için kristalografların standart isimleri olan **uluslararası (Hermann–Mauguin) gösterim**dir. Bunları nasıl okuyacağın (her harf ve sayının ne anlama geldiği), kısa ve tam formların nasıl ilişkili olduğu ve klasik referans çizelgesinin indirilebilir bir kopyası için bkz. **[Simetri gösterimini okumak](symmetry-notation)**.

## Gruplar nasıl gönderilir

Locus size her grubu hazır bir **cluster ön ayarı** — düğüm grafiğine bıraktığın kendi kendine yeten bir yapı-adımları demeti — olarak verir. Ön ayarlar standart kısaltmayla adlandırılır: `p1`, `p2`, `pm`, `pg`, `cm`, `pmm`, `pmg`, `pgg`, `cmm`, `p4`, `p4g`, `p4m`, `p3`, `p31m`, `p3m1`, `p6` ve `p6m`. Aynaları ve dönmeleri elle kablolamanız gerekmez; cluster o grubun simetrisinin bütün tarifini taşır.

Bir tanesini kullanmak için:

1. Düğüm paletinde istediğiniz grubu arayın (örneğin `p4m`) ve cluster'ını bırakın.
2. Ona **motifinizi** — tekrarlanmasını istediğiniz küçük çizimi — besleyin.
3. Hücre boyutunu ve karşıdan karşıya ve yukarıdan aşağıya kaç kez tekrarlanacağını ayarlayın.

Her cluster size üç çıkış verir:

- **Pattern** (Desen) — bitmiş döşeme.
- **Domain** (Temel bölge) — grubun tekrarlandığı en küçük bölge olan temel bölge.
- **Guides** (Kılavuzlar) — motifinizi grubun gerçek simetrisine karşı konumlandırabilmeniz için çizilmiş ayna doğruları ve dönme merkezleri.

## Dört kafes

Her duvar kağıdı grubu, tekrarlayan hücresinin şekli olan bir alttaki **kafes** üzerine inşa edilir ve on yedisi **dört kafes ailesine** ayrılır. Her ailenin kendi sayfası vardır, içindeki her grup, her biri üç şekil olarak gösterilir: **döşeme** görünümü (motif tekrarlanmış, temel bölge karosu renklendirilmiş ve `V1`/`V2` hücre vektörleri işaretlenmiş ve cluster'ın ne yaptığının bir açıklaması), grubun **cluster düğümü** ve standart uluslararası gösterimde **simetri-öğeleri** görünümü (çift çizgiler olarak ayna doğruları, kesikli kayma doğruları ve altıgen = 6-katlı, kare = 4-katlı, üçgen = 3-katlı, elmas = 2-katlı olarak dönme merkezleri). Döşeme ve onun renklendirilmiş temel bölgesi **Pattern**/**Domain** çıkışlarıdır; gösterim **Guides** çıkışıdır.

- **[Eğik kafes](oblique-lattice)** — `p1`, `p2`. Genel bir paralelkenar hücre; yalnızca ötelemeler ve yarım dönüşler, ayna veya kayma yok.
- **[Dikdörtgen kafes](rectangular-lattice)** — `pm`, `pg`, `pmm`, `pmg`, `pgg`, artı merkezlenmiş-dikdörtgen (eşkenar dörtgen) `cm` ve `cmm`. Hücre kenarları boyunca ayna ve kayma doğruları.
- **[Kare kafes](square-lattice)** — `p4`, `p4m`, `p4g`. Aynalı veya aynasız 4-katlı dönmeler.
- **[Altıgen kafes](hexagonal-lattice)** — `p3`, `p3m1`, `p31m`, `p6`, `p6m`. İki ayna grubunda aynalarla 3- ve 6-katlı dönmeler.

## "Upright" seçeneği

Dokuz grup eğik veya altıgen bir ızgara üzerinde oturur, bu da bitmiş desen bloğunun temiz bir dikdörtgen yerine yatan bir paralelkenar olarak çıkabileceği anlamına gelir. Bu gruplar için — `p1`, `p2`, `cm`, `cmm`, `p3`, `p6`, `p3m1`, `p31m`, `p6m` — cluster, sonucu düzenlemesi, kırpması ve dışa aktarması daha kolay eksene-hizalı bir bloğa düzeltir (deskew) bir **Upright** anahtarı sunar. Her zaman dikdörtgen olan sekiz grubun buna ihtiyacı yoktur, bu yüzden seçeneği göstermezler.

> [!NOTE]
> Upright'ı açmak yalnızca Pattern'i kareler. Domain ve Guides katmanları orijinal yönlerini korur, bu yüzden o kılavuz doğrularının kareleştirilmiş bir desene açılı oturması sizi şaşırtmasın.

## Bırakılmış bir cluster'ı tazelemek

Düğüm grafiğine bir cluster bıraktığınızda, tarifin kendi **gömülü kopyasını** getirir. Bu dosyanızı kendine yeten yapar — ama aynı zamanda bırakılan bir cluster'ın bir anlık görüntü olduğu anlamına da gelir. Ön ayar daha sonra iyileştirilirse, zaten yerleştirilmiş bir cluster kendi kendine değişmez. Güncellenmiş bir sürüm almak için paletten taze bir kopyayı **yeniden bırakın**.

> [!CAUTION]
> **Yapıya karşı doğrula**
> Buradaki duvar kağıdı grupları, gönderilen cluster ön ayarları aracılığıyla çalışır — o yol gerçektir ve 17 grubun tümü kapsanmıştır. Ayrı, özel bir yerleşik simetri motoru (grupları değiştirmenin daha cilalı, tek tıklamalı bir yolu) hâlâ geliştirilmektedir. Cluster'ları şu anki çalışma yolu olarak kabul edin ve bağımsız bir motorun mevcut olduğunu varsaymadan önce derlemenizi kontrol edin.

## İlgili

- [Simetri gösterimini okumak](symmetry-notation) — grup kodlarının nasıl okunacağı ve klasik referans çizelgesi.
- [Cluster'lar](clusters) — cluster ön ayarlarının düğüm grafiğinde nasıl davrandığı.
