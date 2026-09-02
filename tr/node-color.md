<!-- breadcrumb -->
[Ana Sayfa](Home) › [Giriş](nodes-input) › Renk

‹ Önceki: [Anahtar](node-toggle) | Sonraki: [Rastgele](node-random) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-color.png" width="60" alt="Renk düğüm simgesi">&nbsp;&nbsp;&nbsp;Renk (düğüm)</h1>

*Rengi vektör olarak çıkaran bir RGBA renk kaynağı.*

<p align="center"><a href="../images/tr/diagrams/node-color.png"><img src="../images/tr/diagrams/node-color.png" width="560" alt="Renk düğüm şeması"></a></p>

**Renk** düğümü bir rengi tutar ve düğüm grafiğine aktarır. En yaygın işi geometriyi renklendirmektir: bir [Stil](node-style) düğümünün **Dolgu** veya **Kontur** girişine bağla; içinden akan geometri — aşağı akıştaki bir [Önizleme](nodes-display)'nin Modelleme penceresinde gösterdiği her şey dahil — o rengi alır.

## Renk seçici

Tam renk seçiciyi açmak için düğümün renk örneğine çift tıkla. Her kontrol aynı renge bağlıdır — herhangi birini hareket ettir, geri kalanı buna göre güncellenir.

<p align="center"><a href="../images/tr/diagrams/color-picker.png"><img src="../images/tr/diagrams/color-picker.png" width="380" alt="Renk düğümünün seçicisi: bir işaretçili ton-doygunluk çarkı, dikey bir açıklık kaydırıcısı ve üstte canlı bir önizleme örneği; ardından her biri bir gradyan kaydırıcısı ve bir sayı alanına sahip H, S, L, R, G, B ve A satırları; ve altta bir Bitti düğmesiyle bir Hex alanı."></a></p>

- **Ton-doygunluk çarkı** — rengi ayarlamak için işaretçiye tıkla veya sürükle. Çark etrafındaki **açı** **ton**dur; **merkezden uzaklık** **doygunluk**tur (merkez = gri, kenar = tam doygun).
- **Açıklık kaydırıcısı** (çarkın yanındaki dikey çubuk) — altta koyu, üstte açık. Çark, o açıklık dilimini göstermek için yeniden boyanır.
- **Önizleme örneği** — sağdaki büyük panel, saydamlığı dahil mevcut rengi gösterir.
- **H · S · L** — **Ton** (0–360°), **Doygunluk** (0–100%), **Açıklık** (0–100%). Her birinin bir kaydırıcısı ve içine yazabileceğin bir sayı alanı vardır.
- **R · G · B** — **Kırmızı**, **Yeşil** ve **Mavi** kanalları (0–255) — aynı renk, ekran ana renkleri olarak ifade edilir.
- **A** — **Alfa**, 0 (tam saydam) ile 100% (tam opak) arasındaki opaklık.
- **Hex** — altı haneli hex kodu. Oradan oku, ya da doğrudan bir renge atlamak için bir tane yaz.
- **Bitti** — seçiciyi kapatır; düğüm bıraktığın rengi korur.

**Kategori:** Giriş · **Ekle menüsü:** Giriş ▸ Renk

## Çıkışlar

- **Renk** — seçilen renk, diğer düğümlerin okuyabileceği bir vektör (RGBA) olarak taşınır.

> [!TIP]
> Bir Renk düğümü yalnızca bir rengi *tutar* — onu geometriye uygulayan [Stil](node-style) düğümüdür. Gerçekleştirmeden önce bir Stil ekle; renk modele işlenir.
