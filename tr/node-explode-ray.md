<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Işını Ayrıştır

‹ Önceki: [Doğruyu Ayrıştır](node-explode-line) | Sonraki: [Yayı Ayrıştır](node-explode-arc) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1>Işını Ayrıştır (düğüm)</h1>
<!-- icon pending: ../images/icons/node-explode-ray.png — Blossom to design + upload -->

*Bir ışının başlangıcı ve üzerindeki bir nokta (Köken, Geçiş).*

<p align="center"><a href="../images/tr/diagrams/node-explode-ray-effect.png"><img src="../images/tr/diagrams/node-explode-ray-effect.png" width="460" alt="Bir ışın, Köken ve Geçiş noktaları vurgu renkli noktalar olarak çıkarılmış."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-explode-ray.png"><img src="../images/tr/diagrams/node-explode-ray.png" width="334" alt="Işını Ayrıştır düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Işını Ayrıştır


Bir ışın, içinden çizildiği gerçek ikinci noktayı hatırlar, bu yüzden Işını Ayrıştır o gerçek noktayı döndürür — ışının yönü boyunca sentetik bir birim adım değil.

> [!NOTE]
> Giriş soketi `herhangi` (gri joker karakter) türündedir, ışına özgü değildir — tüm Ayrıştır ailesinin neden bu şekilde çalıştığı için bkz. [Doğru Parçasını Ayrıştır](node-explode-segment).

## Girişler

- **Işın** (herhangi) — ayrıştırılacak ışın.

## Çıkışlar

- **Köken** (nokta) — ışının başlangıç noktası.
- **Geçiş** (nokta) — ışının yönü boyunca bir nokta.
