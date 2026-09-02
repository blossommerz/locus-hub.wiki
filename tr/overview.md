<!-- breadcrumb -->
[Ana Sayfa](Home) › Düğüm grafiği nasıl çalışır

‹ Önceki: [Görsel programlamanın temelleri](visual-programming) | Sonraki: [Soketler ve kablolar](sockets-and-wires) ›

# Düğümler Penceresi

<!-- /breadcrumb -->

# Düğüm grafiği nasıl çalışır

*Locus Studio'da düğümleri, soketleri, kabloları ve canlı hesaplamayı anlayın.*

Locus Studio'da bir deseni, **düğüm** adı verilen küçük yapı taşlarını kablolayarak inşa edersiniz. Her düğüm tek bir iş yapar — bir sayı üretir, bir şekli döndürür, öğeleri bir listede toplar — ve birinin sonucunun bir sonrakini beslemesi için onları birbirine bağlarsınız. Bütün düzenleme sizin tarifinizdir ve canlı kalır: bir değeri değiştirin, ona bağımlı olan her şey güncellenir.

## Düğümler ve soketler

Her düğümün solunda **giriş soketleri**, sağında **çıkış soketleri** vardır. Kablolar bir değeri bir düğümün çıkışından alıp başka bir düğümün girişine taşır. Bir giriş tek bir kablo tutar — yeni birini bağlamak önceden orada olanın yerini alır. Bir girişte kablo yoksa, doğrudan içine yazdığınız değere döner, bu yüzden birçok düğüm hiçbir şey kablolamadan kullanılabilir.

Bağlantılar kendi üzerlerine döngü yapamaz. Düğüm grafiği her zaman ileriye, kaynaklardan sonuçlara doğru akar.

## Tipli soketler ve kablolar

Soketler **tiplidir**, böylece yalnızca uyumlu şeyler bağlanır ve Locus tipi soketin ve kablonun *görünüşüne* kodlar: her tipin kendi rengi ve şekli vardır, bir **kablo taşıdığı tipin renginde çizilir** ve bir kablonun **kalınlığı** kaç şey taşıdığını söyler — tek bir değer için ince, bütün bir liste için kalın (katı bir çekirdeğin etrafında yarı saydam bir kılıf). Bir **any** soketi, içinden akan şeyin *canlı* tipini benimser, böylece herhangi bir kablonun ne taşıdığını sadece bakarak izleyebilirsiniz.

Tam açıklama — her soket rengi ve şekli, ince-kalın kablo — **[Soketler ve kablolar](sockets-and-wires)** sayfasında.

## Geometriyi içeri ve dışarı almak

Düğümler soyut değerlerle çalışır, bu yüzden çizdiğiniz geometrinin düğüm grafiğine geçip geri gelmesi gerekir. Bir **Referans** düğümü, modelinizden bir şekli düğümlerin işleyebileceği bir şey olarak düğüm grafiğine çeker ve bir **Gerçekleştir** adımı, düğüm grafiğinin sonucunu bitmiş geometri olarak modelinize geri gönderir. Bu geçişin nasıl çalıştığı için [Gerçekleştir ve Referans](realize) sayfasına bakın.
