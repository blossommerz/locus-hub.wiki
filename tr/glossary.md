<!-- breadcrumb -->
[Ana Sayfa](Home) › Sözlük

‹ Önceki: [Veri türü referansı](data-types)

# Referans

<!-- /breadcrumb -->

# Sözlük

*Locus genelinde karşınıza çıkacak temel terimlerin sade dilde tanımları.*

Modelleme tuvalinde, düğüm grafiğinde ve desen araçlarında en sık karşılaşacağınız terimler.

> [!CAUTION]
> **Sürümünüzle doğrulayın**
> Locus hızla gelişiyor. Bu terimlerden bazıları hâlâ üzerinde çalışılan özellikleri tanımlıyor — kesin davranışı kullandığınız sürümle doğrulayın.

## Terimler

- **İlişkisel** — Locus geometrisinin kendisini tanımlayan şeyle bağlantılı kalma biçimi. Tanımlayıcı bir noktayı taşıdığınızda, üzerine inşa edilen her şey güncellenir; çünkü ilişki sabitlenmek yerine hatırlanır.

- **Pişir** — Canlı, ilişkisel geometriyi, kaynakları değiştiğinde artık güncellenmeyen sade, bağımsız şekillere dönüştürür. Bir sonucu dondurmak istediğinizde işe yarar.

- **Köprü** — Modelleme penceresi ile Düğümler penceresi arasındaki bağlantı. Nesneleri tuvalden düğüm grafiğine taşır ve gerçekleştirilen sonuçları geri getirir.

- **Cluster** — Bütün bir alt düğüm grafiğini tek bir düğümün içinde paketleyen ve dikkat çekmesi için "kâğıt yığını" görünümüyle çizilen bir düğüm. Düğüm grafiğinin bir bölümünü düzenlemenin ve yeniden kullanmanın bir yolu.

- **Yapı** — Tasarımınızın, ilişkili geometriden oluşan canlı bir ağ olarak hâli: tuval üzerindeki noktalar, eğriler ve bölgeler, bunları birbirine bağlayan ilişkilerle birlikte.

- **Ayır** — Bir geometri parçasını onu tanımlayan şeyden koparır, böylece bağımsız hâle gelir ve eski kaynağını izlemeyi bırakır.

- **Alan** — Bir desenin tepki verebileceği, uzay boyunca değerlerin veya yönlerin dağılımı.

- **Temel bölge** — Tekrarlayan bir desenin tek karosu. Bir duvar kağıdı grubuna göre çoğaltıldığında, kopyalar düzlemi boşluk veya çakışma olmadan doldurur.

- **Kayan nokta** — Serbestçe hareket etmek yerine üzerinde kaydığı bir eğriye tutturulmuş nokta. Bir doğru parçası, çember veya yay üzerine nokta bıraktığınızda ona bağlanır.

- **Yönetilen geometri** — Köprü tarafından düğüm grafiğinden sizin için oluşturulan şekiller. Tuval üzerinde kilitlidir, elle değil kendi düğümleri tarafından biçimlendirilir.

- **Düğüm** — Düğümler düğüm grafiğindeki tek bir blok. Her düğüm girişler alır, tek bir işi yapar ve sonuçları soketleri aracılığıyla iletir. Aralarında ne aktığını görmek için [veri türü referansına](data-types) bakın.

- **Gerçekleştir** — Bir düğüm sonucunu modelleme tuvalinde gerçek geometriye dönüştürür.

- **Referans** — Var olan bir nesneye canlı bir işaretçi; böylece bir düğüm veya başka bir nesne, onu kopyalamadan kullanabilir.

- **Bölge** — Dolgulu, kapalı bir alan (açık bir eğrinin aksine). [Veri türü referansına](data-types) bakın.

- **Dikiş** — Bir desenin iki karosunun veya parçasının birleştiği çizgi.

- **Kaynakla** — Üst üste duran noktaları teke birleştirir, böylece ayrı parçalar temiz biçimde bir araya gelir. Locus, yapınızı bozacak herhangi bir birleştirmeyi atlar.

- **`_rand`** — Denetimli rastgelelik kullanan desenler için bir adlandırma etiketi. Değişkenlik bir duvar kağıdı grubunun içinde sınırlandığından, genel sonuç sıkı bir tekrarlayan simetri olarak kalır.

- **Duvar kağıdı grubu** — Bir motifin düz bir düzlemi kaplayacak şekilde tekrarlanabileceği 17 matematiksel yoldan biri. Her Locus deseni bunlardan birine karşılık gelir.
