<!-- breadcrumb -->
[Ana Sayfa](Home) › Veri türü referansı

‹ Önceki: [Menü referansı](menus) | Sonraki: [Sözlük](glossary) ›

# Referans

<!-- /breadcrumb -->

# Veri türü referansı

*Düğüm grafiğinde düğümler arasında akan veri türleri ve her birinin taşıdığı şey.*

Düğümler penceresindeki her bağlantı belirli bir **tür** veri taşır. Soketler türe göre renklendirilir ve şekillendirilir, böylece bir düğümün ne beklediğini ve ne ürettiğini — ve iki soketin birbirine kablolanıp kablolanamayacağını — bir bakışta görebilirsiniz.

## Türler

<p align="center"><a href="../images/tr/diagrams/data-types-legend.png"><img src="../images/tr/diagrams/data-types-legend.png" width="72%" alt="On veri türü, her biri kendi soket sembolü ve rengiyle: sayı (açık üzüm rengi halka), nokta (mavi dolu daire), eğri (yeşil üçgen), bölge (turuncu kare), mantıksal (pembe dik üçgen), renk (sarı altıgen), görüntü (camgöbeği dış hatlı kare), metin (arduvaz-gri beşgen), tetikleyici (menekşe içi boş eşkenar dörtgen), herhangi (nokta ile aynı boyutta, nötr dolu nokta)"></a></p>

*Her türün kendi rengi ve soket şekli vardır — soketlerin, kabloların ve lejantların göründüğü her yerde aynı eşleşme.*

| Tür | Şu görünür | Ne taşır |
|---|---|---|
| **sayı** | açık üzüm rengi halka | Tek bir sayı — bir adet, bir aralık, bir yarıçap, bir açı |
| **nokta** | mavi dolu daire | Uzayda bir veya daha fazla nokta |
| **eğri** | yeşil üçgen | Doğrular ve yaylar — açık yollar |
| **bölge** | turuncu kare | Dolu, çevrili bir alan |
| **mantıksal** | pembe dik üçgen | Açık/kapalı bir değer (doğru veya yanlış) |
| **renk** | sarı altıgen | Dolgular ve konturlar için kullanılan bir renk |
| **görüntü** | camgöbeği dış hatlı kare | Bir alana örneklenen bir raster görüntü |
| **metin** | arduvaz-gri beşgen | Bir maske veya etiket gibi metin |
| **tetikleyici** | menekşe içi boş eşkenar dörtgen | Tek seferlik bir darbe (yürütme) — bir [Düğme](node-button)'ye basın, ya da bir tane kabloya, elle çalışan bir düğümü çalıştırmak için |
| **herhangi** | canlı türü üstlenir | İçinden akan her şeyi benimseyen esnek bir soket |

## `herhangi` soketleri hakkında

Bir **herhangi** soketi tek bir türe bağlı kalmaz. İçine bir şey kablolandığında, gerçekten akan değerin rengini ve şeklini benimser — böylece bir bölge taşıyan bir herhangi soketi yeşil, noktalar taşıyan biri mavi görünür.

Bazı düğümlerin soketlerinin bağlandıkça "renk değiştirir" gibi görünmesinin nedeni budur: ne olduklarını değiştirmiyorlar, içlerinden geçen canlı türü yansıtıyorlar. Bir herhangi soketi şu anda ne aksa da, yine de her şeyi kabul eder.

> [!TIP]
> **Kalın bir kablo**, bağlantının tek bir öğe yerine birkaç öğeden oluşan bir *liste* taşıdığı anlamına gelir — örneğin tek bir bölge yerine bölgelerin tüm bir dizisi. Bir düğümün birçok parçaya yayıldığının hızlı bir görsel ipucudur.

> [!NOTE]
> Noktalar, eğriler ve bölgeler geometrinin tüm biçimleridir — noktalar konumlardır, eğriler açık yollardır ve bölgeler doldurabileceğiniz çevrili alanlardır. Sayı, mantıksal, metin ve renk, kendileri şekil olmak yerine o geometriyi tanımlar veya stillendirir.

## Kablolarken soketleri eşleştirmek

<p align="center"><a href="../images/tr/diagrams/data-types-matrix.png"><img src="../images/tr/diagrams/data-types-matrix.png" width="86%" alt="On-a-on bir uyumluluk ızgarası: soldan aşağı çıkış türleri, üstten karşıya giriş türleri. Bir onay işareti geçerli bir bağlantıyı işaretler — köşegen (aynı türden aynı türe) artı tüm herhangi satırı ve sütunu, evrensel olarak uyumlu olarak vurgulanmış; diğer her hücre engellidir"></a></p>

Türleri uyumlu olduğunda bir çıkışı bir girişe bağlayabilirsiniz. Pratikte bu şu anlama gelir:

- Aynı tür her zaman aynı türe bağlanır — bir bölge çıkışı bir bölge girişine, bir sayı bir sayıya.
- Bir **herhangi** soketi herhangi bir türü kabul eder, bu yüzden en esnek bağlantı noktasıdır.
- Somut bir çıkış (mesela bir eğri) farklı bir somut türü (mesela bir renk) bekleyen bir sokete uymaz.

Bir kablo bağlanmıyorsa, iki soketin şekillerinin ve renklerinin uyumlu olup olmadığını kontrol edin — görsel ipucu türlerin uyuşmadığını söylüyordur.

*Çıkışlar (satırlar) girişlere (sütunlar) karşı: bir onay bağlandıkları anlamına gelir. Aynı tür her zaman bağlanır ve **herhangi** — son satır ve sütun — her şeyi köprüler.*

> [!TIP]
> Bir soketin ne taşıdığından emin değilseniz, adını okumak için üzerine gelin ve rengini izleyin. Zaten kablolu bir herhangi soketi, içinden akan canlı türü size gösterir — bu, inşa etmediğiniz bir düğüm grafiğini anlamanın genellikle en hızlı yoludur.
