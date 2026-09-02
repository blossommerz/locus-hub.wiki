<!-- breadcrumb -->
[Ana Sayfa](Home) › Pişir

‹ Önceki: [Referans](reference) | Sonraki: [Düğümlere Dönüştür](convert-to-nodes) ›

# Modelleme ve Düğümleri Köprüleme

<!-- /breadcrumb -->

# Pişir — geometriyi serbest bırak

*Düğümle oluşturulmuş bir nesneyi serbest, düzenlenebilir yapı geometrisine dönüştür.*

<p align="center"><a href="../images/tr/diagrams/bake-vs-detach.png"><img src="../images/tr/diagrams/bake-vs-detach.png" width="100%" alt="Bağı kesen iki işlem karşılaştırılıyor. Üstte: bir Düğüm grafiği çipinden bir nesneye bir bağ uzanır; Pişir etiketli bir makas onu keser (bağ, kesimden sonra kesikli hâle gelir), nesneyi serbest (pişirilmiş) yapı olarak özgür bırakır — düğüm grafiğinden kesilmiş. Altta: bir Yapı çipinden, aynı bağ Ayır etiketli bir makasla kesilir, nesneyi özgür bırakır — yapıdan kesilmiş."></a></p>

**Pişir**, düğüm grafiğinin ([Gerçekleştir](realize) yoluyla) oluşturduğu bir nesneyi alır ve onu kendisini oluşturan düğüm grafiğinden **ayrılmış**, **serbest, düzenlenebilir yapı geometrisine** dönüştürür. "Bu düğüm çıktısını beğendim; şimdi onu elle düzenleyeyim" sorusunun cevabıdır.

## Nasıl çalışır

Modelde gerçekleştirilmiş (yönetilen) bir nesne seçin ve **Pişir**'i çalıştırın (Düzen menüsü, palet ya da model araç çubuğunda Ayır'ın yanında). Seçtiğiniz şey ne kadarının pişeceğini belirler: bir düğümün **tüm grubunu** seçmek düğümün tamamını pişirir, ya da tek tek nesneler seçmek yalnızca onları pişirir — gerisini canlı bırakan bir *seçici pişirme*. Locus:

- düğümün geometrisini yeni serbest nesnelere **klonlar**,
- hiçbir şeyin ortada kalmaması için tanımlayıcı noktaları iç içe bir **"İskele"** alt grubuna toplar (dış grubu sürüklemek tüm montajı taşır),
- bunu **"&lt;çıkış&gt; (pişirilmiş)"** adlı bir grupla sarar ve
- orijinal düğüm çıktısını **gizler** (düğüm grafiği girişlerini değiştirirsen yeniden görünür).

Pişirme tamamen geri alınabilir.

## Pişir ve Ayır

Bunlar birbirinden farklı iki "bağı kes" işlemidir ve ayrım önemlidir:

- **[Ayır](duplicate-detach)** bir nesneyi **yapı** soyundan koparır. Yalnızca yapıyla ilgilidir — düğüm sahipli (yönetilen) nesneleri bilerek atlar.
- **Pişir** düğümün **oluşturduğu** bir nesneyi **düğüm grafiğinden** koparır.

Kısaca: **Ayır yapıdan keser; Pişir düğüm grafiğinden keser.**
