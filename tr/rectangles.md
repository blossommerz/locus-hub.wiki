<!-- breadcrumb -->
[Ana Sayfa](Home) › Dikdörtgenler ve kareler

‹ Önceki: [Pergel ve cetvel](compass-straightedge) | Sonraki: [Shift ile kısıtlama](constrain) ›

# Modelleme — Çizim

<!-- /breadcrumb -->

# Dikdörtgenler ve kareler

*Locus'ta dikdörtgen ve kare inşa etmek, ve her aracın noktalarını nasıl yerleştirdiği.*

<p align="center"><a href="../images/tr/diagrams/rectangle-methods.png"><img src="../images/tr/diagrams/rectangle-methods.png" width="100%" alt="Tıklama sırasına göre numaralanmış üç yerleştirme yöntemi. Dikdörtgen: XY hizalı — iki karşı köşeye tıkla (1, 2); eksene hizalı kalır. Dikdörtgen: yönlü — eğik bir kenar ayarlamak için iki komşu köşeye tıkla (1, 2), sonra üçüncü tıklama genişliği ayarlar. Kare — iki komşu köşeye tıkla (1, 2); eşit kenar otomatik olarak 90°'de kilitlenir, bir dik açı işaretçisi ve eşit uzunluk işaretleriyle gösterilir."></a></p>

Locus, dört kenarlı şekilleri yerleştirmenin birkaç yolunu sunar; her biri istediğiniz şekli düşünmenin farklı bir yoluna uygundur. Bu sayfa dikdörtgen ve kare araçlarını kapsar.

## Dikdörtgenler

İki dikdörtgen aracı vardır ve fark hangi köşelere tıkladığınızdır.

**XY hizalı dikdörtgen**, yatay ve dikey eksenlere kare kalır. Onu **iki karşı köşeye** tıklayarak yerleştirirsiniz — bir köşe ve ondan çapraz karşıdaki köşe. Ne sürüklerseniz sürükleyin, kenarlar ızgaraya hizalı kalır.

**Yönlü dikdörtgen** herhangi bir açıda oturabilir. Onu **iki komşu köşeye** tıklayarak yerleştirirsiniz — bu ilk kenar hem uzunluğu hem dikdörtgenin eğimini ayarlar — sonra karşı kenarın genişliğini ayarlarsınız. Bu genişliği iki şekilde ayarlayabilirsiniz: uzak kenarın içinden geçmesi gereken bir **geçiş noktasına** tıklayarak, ya da doğrudan bir **genişlik değeri** yazarak. Bu, ızgaradan döndürülmüş bir dikdörtgen istediğinizde başvurulacak araçtır.

## Kareler

**Kare** aracı, yönlü dikdörtgenin ilk iki tıklaması gibi çalışır, ama şekil kare olarak kilitlenir. Bir kenarı ayarlamak için **iki komşu köşeye** tıklarsınız, diğer kenar ondan sabit 90° döndürülür — bu yüzden genişlik her zaman otomatik olarak kenar uzunluğuyla eşleşir. Üçüncü tıklamaya gerek yok.

> [!TIP]
> İkinci köşeyi yerleştirirken **Shift**'i basılı tutarak XY hizalı dikdörtgenden de gerçek bir kare elde edebilirsiniz — eşit genişlik ve yükseklik zorlar. Bkz. [Shift ile oluşturmayı kısıtlamak](constrain).

## Dikdörtgenler ve kareler dış hatlardır, dolgu değil

Dikdörtgenler ve kareler dolu bir renk bloğu olarak değil, bir **dış hat grubu** olarak çizilir. Her biri, birlikte tutulan dört köşe noktası ve dört sınır doğru parçasından oluşan düzenli bir demettir. Bu, Locus'un "eğrileri çiz, isteğe göre doldur" yaklaşımıyla eşleşir — önceden zorla dolu bir bölge yerine, isterseniz daha sonra doldurabileceğiniz düzenlenebilir dış hat geometrisi elde edersiniz.

Köşeler gerçek noktalar olduğu için, yeniden boyutlandırmak için herhangi bir köşeyi sürükleyebilirsiniz ve bunu yaparken şekil düzgün bir dikdörtgen olarak kalır. Dikdörtgeni silmek, tüm grubunu temizce kaldırır. Sıfır genişlik veya yükseklikli bir dikdörtgen reddedilir, bu yüzden yanlışlıkla düz bir tane oluşturamazsınız.

## İlgili

- **Düğüm grafiğinde:** [Dikdörtgen: XY hizalı](node-rectangle-xy-aligned) · [Dikdörtgen: yönlü](node-rectangle-directed) · [Kare](node-square) — aynı dikdörtgenleri düğüm olarak inşa edin.
