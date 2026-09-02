<!-- breadcrumb -->
[Ana Sayfa](Home) › Referans

‹ Önceki: [Gerçekleştir](realize) | Sonraki: [Pişir](bake) ›

# Modelleme ve Düğümleri Köprülemek

<!-- /breadcrumb -->

# Referans — modelden düğüm grafiğine

*Referans düğümü, bir model nesnesini düğüm grafiğine canlı bir işaretçi olarak besler.*

**Referans**, diğer köprü düğümüdür. Bir model nesnesine **canlı bir işaretçidir**,
o nesnenin geometrisini düğüm grafiğine besler. Elle bir motif çizin, ona referans verin ve
düğüm grafiği onu dizebilir, dönüştürebilir ve değiştirebilir.

## Bir Referans oluşturmak

Referans'ın bir Ekle-menüsü düğmesi yoktur; bir seçimden bir tane oluşturursunuz:

1. Modelleme penceresinde (tuval veya Katmanlar paneli) bir veya daha fazla nesne seçin.
2. **Düğümlerde referansla**'yı çalıştırın (Düzen menüsü veya komut paleti).

Seçiminiz için düğüm grafiğinde, nesnenin adıyla etiketlenmiş bir Referans düğümü belirir.

## Bir grup seçmek bütününe referans verir

Bir **grubu** referans vermek, size grubun birleşik geometrisine çözülen tek bir Referans
düğümü verir — üye başına bir düğüm değil. Doğrudan seçilmiş bir üye yine kendi başına
referans alır. Yani ayrıntı düzeyini seçtiğiniz şeyle belirlersiniz.

## Bu canlı bir bağlantıdır

Referans bir işaretçi olduğu için, model nesnesini düzenlemek düğüm grafiğine akan şeyi
günceller. Ve bağlantı iki yönde de izlenir: **model nesnesini silmek, ona işaret eden
Referans düğümünü de kaldırır** (sarkan bir işaretçi hiçbir şeye çözülmez).
Buna karşın Referans düğümünü silmek, nesneyi asla silmez — o yalnızca bir
işaretçidir.

## Eşleşen yön

Referans'ın karşılığı **[Gerçekleştir](realize)**'dir: Referans düğüm grafiğini
gerçek geometriye işaret ettirir; Gerçekleştir düğüm grafiği geometrisini gerçek yapar.
