<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Seri

‹ Önceki: [Alan](node-area) | Sonraki: [Topla](node-collect) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-series.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-series.png" width="60" alt="Seri düğüm simgesi">&nbsp;&nbsp;&nbsp;Seri (düğüm)</h1>

*Eşit aralıklı sayıların bir listesi — dizin güdümlü desenlerin üzerine eşlendiği dizin dizisi.*

<p align="center"><a href="../images/tr/diagrams/node-series.png"><img src="../images/tr/diagrams/node-series.png" width="334" alt="Seri düğüm şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Seri


## Girişler

- **Adet** (sayı) — kaç değer üretileceği (varsayılan 100).
- **Başlangıç** (sayı) — ilk değer (varsayılan 0).
- **Adım** (sayı) — değerler arasındaki artış (varsayılan 1).

## Çıkışlar

- **Değerler** (sayı) — bir **liste**: `Başlangıç, Başlangıç+Adım, Başlangıç+2·Adım, …`, `Adet` değer. 0 veya daha küçük bir `Adet`, boş bir liste verir.

## Seri ne işe yarar

**Seri**, çıplak bir sayı dizisi üreten tek düğümdür — bir dizin listesi `0, 1, 2, … N−1` (Başlangıç 0, Adım 1 ile). Dizinleri açılara, yarıçaplara, sayılara — desenin neye ihtiyacı varsa ona — dönüştürmek için **liste-duyarlı Hesap**'a, ve bir liste üzerinde eşleme yapan herhangi bir düğüme ([Nokta: Kutupsal](node-point-polar) ve dönüştürme girişleri) besleyin.

Bir liste **kalın bir kablo** üzerinde ilerler. Dizin güdümlü, parametrik sayılı desenleri mümkün kılan da budur — **Adet**'i değiştirin ve tüm desen ölçeklenir.

## İlgili

- [Nokta: Kutupsal](node-point-polar) — liste yarıçapı/açısından noktalar oluştur
- [Hesap](node-math) — bir liste üzerinde bir işlemi eşle
- [Listeler ve koleksiyonlar](lists-collections)
- [Phyllotaxis](phyllotaxis) — amiral gemisi tarif
