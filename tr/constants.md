<!-- breadcrumb -->
[Ana Sayfa](Home) › Sabitler ve birim dönüşümleri

‹ Önceki: [Listeler ve koleksiyonlar](lists-collections) | Sonraki: [Genel bakış](node-library) ›

# Düğümler Penceresi

<!-- /breadcrumb -->

# Sabitler ve birim dönüşümleri

*Yalnızca adlarını yazarak düğüm grafiğine doğrudan bırakabileceğin adlandırılmış değerler — matematik sabitleri ve milimetre ↔ çalışma birimi dönüşümleri.*

Düğüm paletinde bir sabitin **adını** yaz ve Enter'a bas: Locus, o sabitin adını taşıyan o değeri tutan bir [Sayı](node-number) düğümü düşürür. Adlar **bulanık eşleştirilir**, böylece birkaç harf onları bulur (`gold` → `goldenAngle`, `mmto` → mm-to-birim ailesi). Hızlı-giriş paleti için bkz. [Düğüm ekleme ve bağlama](adding-nodes).

## Matematik sabitleri

| Ad | Değer | Notlar |
|---|---|---|
| `pi` | 3.14159… | π |
| `tau` | 6.28319… | 2π — tam bir tur; `tau / N`, çemberi N'ye böler |
| `e` | 2.71828… | Euler sayısı |
| `phi` | 1.61803… | altın oran |
| `sqrt 2` | 1.41421… | |
| `sqrt 3` | 1.73205… | |
| `sqrt 5` | 2.23607… | |
| `silver` | 2.41421… | gümüş oran, 1 + √2 |
| `goldenAngle` | 137.50776° | **derece** cinsinden, Döndür'ün Açı°'sıyla eşleşir |

## Birim dönüşümü sabitleri

[Düğüm sayıları her zaman milimetre olduğundan](preferences#the-node-graph-is-always-millimeters), bu sabitler **çalışma birimine** ve ondan dönüştürür. Bir değeri birimler arasında taşımak için onu bir ile çarp.

| Ad | Değer | Kullanım |
|---|---|---|
| `intomm` | 25.4 | inç → mm |
| `mmtoin` | 0.03937… | mm → inç |
| `fttomm` / `mmtoft` | 304.8 / 0.00328… | fit ↔ mm |
| `mtomm` / `mmtom` | 1000 / 0.001 | metre ↔ mm |
| `sqintosqmm` / `sqmmtosqin` | 645.16 / 0.00155… | inç kare ↔ mm² |

Aynı dört sabit (uzunluk her iki yönde, alan her iki yönde) mm dışındaki her birim için vardır ve uygulamaya eklenen her yeni birim, kendi setini otomatik olarak alır.

---

## Örnekler

### `goldenAngle` — bir phyllotaxis dağılımı

<p align="center"><a href="../images/tr/diagrams/const-golden-angle.png"><img src="../images/tr/diagrams/const-golden-angle.png" width="100%" alt="Bir phyllotaxis ayçiçeği dağılımı — ardışık 137.5° dönüşlerde yerleştirilmiş noktalar, yarıçap indeksin karekökü ile büyüyor"></a></p>

Her öğeyi sonrakinden `goldenAngle` kadar daha ileri yerleştir ve dönüşler asla hizalanmaz — bir ayçiçeğini paketleyen düzgün, tekrarlamayan yayılım. **Düğüm kurulumu:** [Seri](node-series) → [Hesap](node-math) × `goldenAngle` (açılar) ve Hesap `^ 0.5` × aralık (yarıçaplar) → [Nokta: Kutupsal](node-point-polar) → [Yerleştir](node-place). Tam yürüyüş için [Phyllotaxis](phyllotaxis) sayfasına bak.

### `tau` — çift N-katlı simetri

<p align="center"><a href="../images/tr/diagrams/const-tau.png"><img src="../images/tr/diagrams/const-tau.png" width="60%" alt="Tau bölü 6 kadar döndürülen bir ok, temiz altı katlı bir rozete dönüşüyor"></a></p>

Tam bir tur `tau`'dur, böylece `tau / N` çemberi tam olarak N'ye böler — 60 yazıp umut etmeye gerek yok. **Düğüm kurulumu:** [Sayı](node-number) `tau` → [Hesap](node-math) (÷ 6) → [Döndür](node-rotate) (sonuçtan Açı°, Tekrar 6, Merkez başlangıç noktasında) → temiz bir altı katlı rozet.

### `mmtoin` — inç cinsinden çalışmak

<p align="center"><a href="../images/tr/diagrams/const-unit-convert.png"><img src="../images/tr/diagrams/const-unit-convert.png" width="80%" alt="25,4 mm'lik bir değer mmtoin ile çarpılıyor, 1.00 inç veriyor"></a></p>

Düğüm grafiği her zaman milimetre cinsindendir; onu inç cinsinden okumak veya dışa aktarmak için bir değeri `mmtoin` ile çarp (`intomm` diğer yöne gider, alanlar için `sqmmtosqin`). **Düğüm kurulumu:** değer → [Hesap](node-math) (× `mmtoin`).

## İlgili

- [Düğüm ekleme ve bağlama](adding-nodes) — hızlı-giriş paleti · [Hesap](node-math) · [Phyllotaxis](phyllotaxis)
