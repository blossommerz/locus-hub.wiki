<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Eğri Üzerinde Nokta

‹ Önceki: [Böl](node-divide) | Sonraki: [Elips Üzerinde Nokta](node-point-on-ellipse) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-on-curve.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-on-curve.png" width="60" alt="Eğri Üzerinde Nokta düğümü simgesi">&nbsp;&nbsp;&nbsp;Eğri Üzerinde Nokta (düğüm)</h1>

*Bir eğri boyunca giden bir nokta — `t`, bir doğru parçasında bir kesir (0–1), bir çember veya yayda bir açı (radyan), bir ışın boyunca bir mesafe ya da sonsuz bir doğru boyunca işaretli bir mesafedir.*

<p align="center"><img src="../images/tr/diagrams/node-point-on-curve.png" width="334" alt="Eğri Üzerinde Nokta düğümü diyagramı"></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Eğri Üzerinde Nokta

## Girişler

- **Curve** (eğri) — noktanın üzerinde gittiği ana nesne: bir doğru parçası, ışın, sonsuz doğru, çember ya da yay.
- **t** (sayı, düzenlenebilir) — ana nesne boyunca noktanın nerede durduğu. `t`'nin *anlamı* ana nesneye göre değişir, modelleme görünümündeki kayan noktayla tam olarak eşleşir:
  - **Doğru parçası** — 0'dan (başlangıç) 1'e (bitiş) bir **kesir**.
  - **Çember veya yay** — radyan cinsinden bir **açı**.
  - **Işın** — ışının başlangıcından bir **mesafe**.
  - **Sonsuz doğru** — doğrunun çıpasından, doğru boyunca işaretli bir **mesafe** (her iki yönde).

## Çıkışlar

- **Point** (nokta) — eğri üzerinde `t`'deki nokta. Eğri başına bir nokta; birçoğunu taramak için bir eğri listesi bağlayın, ya da `t`'yi bir [Kaydırıcı](node-slider)'dan sürün.

## İlgili

- **Modelleme görünümünde:** [Nesne Üzerinde Nokta](construct-point-on-object) — aynı kayan noktayı doğrudan tuval üzerinde yerleştirin.
- [Düğümlere Dönüştür](convert-to-nodes), bir kayan noktayı yeniden kurarken bu düğümü üretir; `t` değeri dışarıda bir **Kaydırıcı** olarak çıkar, böylece nokta ayarlanabilir kalır.
- Bir **elips** üzerinde giden bir nokta için, bkz. [Elips Üzerinde Nokta](node-point-on-ellipse) — bir elipsin üzerinde gidilecek analitik bir eğrisi yoktur, bunun yerine üç eksen noktasını alır.
