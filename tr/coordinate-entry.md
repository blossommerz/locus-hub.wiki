<!-- breadcrumb -->
[Ana Sayfa](Home) › Koordinat girme

‹ Önceki: [Noktalar](points) | Sonraki: [Doğrular, ışınlar ve doğru parçaları](lines) ›

# Modelleme — Çizim

<!-- /breadcrumb -->

# Koordinat yazmak

*Onları komut paletine kendi birimlerinde, mutlak veya göreli olarak yazarak bir noktayı tam koordinatlara bırakın.*

Bazen bir noktanın tam olarak nereye gideceğini bilirsiniz. Tıklayıp sonra Katmanlar panelinde düzeltmek yerine, koordinatları doğrudan modelleme **komut paletine** yazın.

## Koordinatlarla bir nokta yerleştirmek

Modelleme penceresi odaklanmışken komut paletini açın ve **virgül veya boşlukla** ayrılmış bir sayı çifti yazın:

```
40, 25
```

Locus bir **New Point (40, 25)** komutu sunar; **Enter**'a basın, orada serbest bir nokta düşürür ve onu seçer — tek bir geri alma adımı.

## Milimetre değil, kendi birimlerin

Sayılar ([Ayarlar](preferences)'da ayarlanan) **geçerli görüntüleme biriminde** okunur ve sizin için dönüştürülür. Locus, altta tüm geometriyi **milimetre** cinsinden saklar, ama çalışma biriminiz o değilse mm cinsinden düşünmeniz gerekmez — inç cinsinden `1, 0.5` yazın ve bir inç öteye, yarım inç yukarıya bir nokta alırsınız. Önizleme, onaylayabilmeniz için birimi gösterir.

## Seçili bir noktaya göreli

Önce tek bir nokta seçin, sonra girişe **`+`** veya **`−`** ile başlayın, Locus çifti o noktadan bir **ofset** olarak okur:

- Seçili nokta (0.5, 0.5)'te, `+0.1, 0.5` yazın → (0.6, 1.0)'da yeni bir nokta.

Tek bir nokta seçili **değilken**, baştaki bir işaret yalnızca negatif bir koordinattır — `-5, 3` yine de (−5, 3)'te mutlak bir nokta yapar.

> [!TIP]
> Kısayol bir işaretle veya bir ondalık noktayla başlayabildiğinden, palet harfler ve rakamların yanı sıra **`.`, `+` ve `−` ile de açılır**. Yalnızca koordinatı yazmaya başlayın — önce paleti açmanız gerekmez.

## Zaten yerleştirdiğiniz bir noktayı taşımak

Mevcut bir noktayı yeniden konumlandırmak için, Katmanlar panelindeki satırını genişletin ve **X / Y** alanlarını düzenleyin — bunlar sade bir sayı değil, aritmetik de kabul eder: `+`, `−`, `*` ve `/`, normal öncelikle (böylece `10*2+5` 25 olarak okunur). Aynı ifadeler düğüm sayı girişlerinde de çalışır. Bkz. [Noktalar](points).

> [!NOTE]
> **Milimetre iç birimdir.** Birim taşıyan bir alana yazdığınız her şey — burada, Katmanlar-paneli X/Y alanları ve düğüm sayı girişleri — saklama için milimetreye ve okuma için görüntüleme birimine geri dönüştürülür. Bir sayı bir birim-dönüşüm faktörü kadar yanlış görünüyorsa, Ayarlar'da çalışma birimini kontrol edin.

## İlgili

- [Noktalar](points) · [Ayarlar](preferences)
