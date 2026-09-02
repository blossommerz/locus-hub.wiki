<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Desene Göre Koru

‹ Önceki: [Aralığı Koru](node-keep-range) | Sonraki: [Hesap](node-math) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-keep-by-pattern.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-keep-by-pattern.png" width="60" alt="Desene Göre Koru düğümü simgesi">&nbsp;&nbsp;&nbsp;Desene Göre Koru (düğüm)</h1>

*Öğeleri bir metin maskesine ya da bir dizin listesine göre koruyun; gerisi Reddedilenler'e gider.*

<p align="center"><a href="../images/tr/diagrams/node-keep-by-pattern.png"><img src="../images/tr/diagrams/node-keep-by-pattern.png" width="334" alt="Desene Göre Koru düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Desene Göre Koru

## Girişler

- **Geometri** (herhangi) — filtrelenecek liste.
- **Desen** (herhangi) — bir **metin maskesi** ([Metin](node-text) düğümü bağlayın). Ya tekrarlayan bir **0/1 veya T/F** maskesi, 1/T = koru (örn. `100` her üçüncü öğeyi korur), ya da korunacak öğelerin **virgülle ayrılmış dizin listesi** (örn. `0,2,5`; negatif bir dizin sondan sayar).

## Çıkışlar

- **Korunanlar** (herhangi) — desenin seçtiği öğeler.
- **Reddedilenler** (herhangi) — geri kalanı, canlı olarak — böylece stillendirebilir ya da yeniden kullanabilirsiniz.

## Desene Göre Koru ne işe yarar

Koru ailesinin en anlatımlı üyesi — tam olarak hangi öğelerin korunacağını **metin** olarak yazarsınız. Kısa bir maske listenin tamamı boyunca **tekrarlanır**: `110` ikisini korur, birini bırakır, ikisini korur, birini bırakır ve böyle devam eder. Ya da `0,2,5` gibi bir dizin listesiyle tam konumları adlandırın. Maskeyi bir [Metin](node-text) düğümünden **Desen**'e kablolayarak besleyin.

Seçim basit bir adım ([Her N'inciyi Koru](node-filter-by-index)) veya sağlam bir blok ([Aralığı Koru](node-keep-range)) değilken — keyfi, tekrarlayan ya da elle seçilmiş bir küme istediğinizde — buna başvurun.

## İlgili

- [Metin](node-text) — Desen'e kabladığınız maske dizesini tutar
- [Her N'inciyi Koru](node-filter-by-index) — bir maske yerine sabit bir adım
- [Aralığı Koru](node-keep-range) — bir maske yerine bitişik bir blok
- [Listeler ve koleksiyonlar](lists-collections) — bir listenin tek bir kablo üzerinde nasıl ilerlediği
