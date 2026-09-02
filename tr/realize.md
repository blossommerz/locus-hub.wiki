<!-- breadcrumb -->
[Ana Sayfa](Home) › Gerçekleştir

‹ Önceki: [Çıkış](node-cluster-output) | Sonraki: [Referans](reference) ›

# Modelleme ve Düğümleri Köprülemek

<!-- /breadcrumb -->

# Gerçekleştir — düğüm grafiğini modele aktarma

*Gerçekleştir düğümü, düğüm grafiğinin geometrisini Modelleme penceresinde gerçek yapar.*

<p align="center"><a href="../images/tr/diagrams/realize-reference-bridge.png"><img src="../images/tr/diagrams/realize-reference-bridge.png" width="100%" alt="Modelleme | Düğümler ayrımı boyunca veri akışı: Modelleme penceresinde çizilmiş bir nesne, bir Referans düğümü tarafından (canlı bir işaretçi, model → düğüm grafiği) düğüm grafiğine çekilir, düğüm işlemlerinden akar ve çıktısı gerçekleştirilmiş geometri olarak modele geri gönderilen, düğüm grafiğinin yönettiği bir Gerçekleştir düğümüne ulaşır (düğüm grafiği → model). Referans ve Gerçekleştir, iki pencere arasındaki iki zıt yönlü köprüdür."></a></p>

**Gerçekleştir**, iki köprü düğümünden biridir. Düğüm grafiğinin bir dalının ürettiği
geometriyi alır ve Modelleme penceresinde **gerçek nesneler olarak somutlaştırır** — görebileceğin,
stillendirebileceğin ve dışa aktarabileceğin canlı bir çıktı.

## Nasıl çalışır

İstediğin geometriyi bir **Gerçekleştir** düğümüne bağla. Sonucu modelde yönetilen
nesneler olarak görünür — "yönetilen" demek düğüm grafiğinin onlara sahip olması demektir: düğüm grafiği
güncellendiğinde onlar da güncellenir ve Gerçekleştir düğümünü kaldırmak, oluşturduğu nesneleri de kaldırır.

Düğüme bir ad ver (başlığına çift tıkla); oluşturduğu nesneler bu adı Katmanlar panelinde
alır, bu yüzden iyi adlandırılmış bir Gerçekleştir model tarafını düzenli tutar.

## Gerçekleştir olağan bitiş noktasıdır

Çoğu düğüm grafiği bir Gerçekleştir düğümüyle biter — parametrik bir ağın gerçekten
dışa aktarabileceğin ve kullanabileceğin bir şeye dönüşmesi böyle olur. Her biri bir tasarımın farklı bir
parçasını gerçekleştiren birkaç tane olabilir.

## Sonucu elle düzenlemek istediğinde

Gerçekleştirilmiş bir nesne düğüm grafiği tarafından yönlendirilir, bu yüzden onu modelde serbestçe düzenleyemezsin. Onu
serbest, düzenlenebilir geometriye koparmak için **[Pişir](bake)** kullan.

## Eşleşen yön

Gerçekleştir'in karşılığı **[Referans](reference)**tır — Gerçekleştir düğüm
grafiğini gerçek yaparken, Referans düğüm grafiğini zaten gerçek olan bir şeye *işaret eder*.
