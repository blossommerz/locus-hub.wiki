<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Hesap

‹ Önceki: [Desene Göre Koru](node-keep-by-pattern) | Sonraki: [XY Ayır](node-separate-xy) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-math.png" width="60" alt="Hesap düğümü simgesi">&nbsp;&nbsp;&nbsp;Hesap (düğüm)</h1>

*Satır içi bir açılır menüden iki sayıyı birleştir (Topla / Çıkar / Çarp / Böl / Mod / Üs); sıfıra bölmeye ve sonsuz olmayan sonuçlara karşı korur. Listeye duyarlı.*

<p align="center"><a href="../images/tr/diagrams/node-math.png"><img src="../images/tr/diagrams/node-math.png" width="334" alt="Hesap düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Hesap


## Girişler

- **A** (sayı) — birinci işlenen.
- **B** (sayı) — ikinci işlenen.

## Çıkışlar

- **Sonuç** (sayı) — A ve B, seçilen işlemle birleştirilir.

> [!NOTE]
> **Mod**, A ÷ B'nin kalanını verir ve her zaman **pozitif yönde sarar** (ham bir `%`'nin aksine), bu yüzden bir dizini veya negatif bir ofseti aralığa geri sarmak için güvenlidir — 0'ın hemen altındaki bir değer, negatif değil, B'nin hemen altında çıkar.
>
> **Üs**, A'yı B'nin kuvvetine yükseltir (`A^B`) — yani `A ^ 0.5` bir karekök alır, [Phyllotaxis](phyllotaxis) tarifinin yarıçapını eşit biçimde büyütmek için kullandığı numaradır.

## Listeye duyarlı

A ve B tek bir sayı olmak zorunda değildir. Bir **liste**yi ikisinden birine besle ve Hesap işlemi onun üzerine eşler: bir liste bir skalere karşı **yayınlanır** (skaler her öğeye uygulanır), iki liste ise **dizin dizine eşleşir** (daha kısa olana kadar). [Seri](node-series) düğümünün bir dizin listesini tek bir düğümde bütün bir açı veya yarıçap listesine dönüştürmesini sağlayan da budur. [Listeler ve koleksiyonlar](lists-collections) sayfasına bak.
