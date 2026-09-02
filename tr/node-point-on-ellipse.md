<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Elips Üzerinde Nokta

‹ Önceki: [Eğri Üzerinde Nokta](node-point-on-curve) | Sonraki: [En Yakın Nokta](node-nearest-point) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-on-ellipse.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-on-ellipse.png" width="60" alt="Elips Üzerinde Nokta düğümü simgesi">&nbsp;&nbsp;&nbsp;Elips Üzerinde Nokta (düğüm)</h1>

*Bir elips üzerinde parametrik bir açıda bir nokta — elipsin merkezi ve iki eksen noktası verilerek.*

<p align="center"><img src="../images/tr/diagrams/node-point-on-ellipse.png" width="334" alt="Elips Üzerinde Nokta düğümü diyagramı"></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Elips Üzerinde Nokta

## Girişler

- **Center** (nokta) — elipsin merkezi.
- **Major Axis** (nokta) — büyük eksenin uç noktası; bir yarıçapı ve elipsin döndürmesini belirler.
- **Minor Axis** (nokta) — küçük eksenin uç noktası; diğer yarıçapı belirler.
- **Angle** (sayı, düzenlenebilir) — radyan cinsinden parametrik açı.

## Çıkışlar

- **Point** (nokta) — elips üzerinde o açıdaki nokta. Nokta listeleri dizin dizine eşlenir.

## Neden üç nokta, bir eğri yerine

Bir elips, bir doğru parçası veya çemberin taşındığı gibi analitik bir eğri olarak taşınmaz, bu yüzden bir nokta [Eğri Üzerinde Nokta](node-point-on-curve)'nun diğerlerinde yaptığı gibi basitçe üzerinde *gidemez*. Bunun yerine bu düğüm elipsi merkezinden ve iki eksen noktasından yeniden kurar ve `Angle`'daki noktayı döndürür — modelleme görünümünün bir elips üzerindeki kayan nokta için kullandığı aynı matematik.

## İlgili

- **Modelleme görünümünde:** bir elips veya eliptik yay üzerinde [Nesne Üzerinde Nokta](construct-point-on-object).
- [Elips](node-ellipse) — bu eksen noktalarının tanımladığı elipsi kur.
- [Düğümlere Dönüştür](convert-to-nodes), bir elips veya eliptik yay üzerindeki bir kayan nokta için bunu üretir; `Angle` dışarıda bir **Kaydırıcı** olarak çıkar.
