<!-- breadcrumb -->
[Ana Sayfa](Home) › [Giriş](nodes-input) › Rastgele

‹ Önceki: [Renk](node-color) | Sonraki: [Düğme](node-button) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-random.png" width="60" alt="Rastgele düğümü simgesi">&nbsp;&nbsp;&nbsp;Rastgele (düğüm)</h1>

*Tohumlu bir rastgele sayı — Kaydırıcı'nın rastgele kuzeni.*

<p align="center"><a href="../images/tr/diagrams/node-random.png"><img src="../images/tr/diagrams/node-random.png" width="334" alt="Rastgele düğümü diyagramı"></a></p>

**Rastgele**, bir [Kaydırıcı](node-slider)'nın kullandığı aynı türden bir seriden çekilen bir değer üretir: **[Min, Max]** içinde **Min + k·Step**'e oturur. **Seed**, *hangi* değerin çıkacağını seçer — yeniden atmak için tohumu değiştirin — böylece sonuç, girişlerinden biri değişene kadar her yeniden hesaplamada titremek yerine kararlı kalır.

İki çıkışı vardır ve fark, rastgele desenlerin anahtarıdır:

- **Value**, tek bir sayıdır — tüm düğüm grafiği için tek bir çekiliş.
- **Per-Point**, *uzamsal bir alandır*: örneklendiği her konumda yeni bir çekiliş, kafes konumu başına bir seçim. Her çekiliş, koordinatlarına değil, **konumun dizinine** — kafesin yayma sırasındaki yerine — bağlıdır, böylece bir konumun seçimi, tüm alanı taşısan, ölçeklesen veya döndürsen bile o konuma **yapışık kalır**. Bir `_rand` dağılımının bir desenin her hücresine, dönüştürülmeye rağmen hayatta kalan kendi rastgele döşemesini vermesinin yolu budur.

**Kategori:** Giriş · **Ekle menüsü:** Giriş ▸ Rastgele

## Girişler

- **Seed** (sayı) — hangi değerin çekileceği; yeniden atmak için değiştirin.
- **Min** / **Max** (sayı) — aralığın uçları.
- **Step** (sayı) — çekilişin oturduğu artış.

## Çıkışlar

- **Value** (sayı) — bir çekiliş, bağlandığı her yerde paylaşılır. **Min + k·Step** serisine oturur; yeniden atmak için **Seed**'i değiştirin.
- **Per-Point** (alan) — düz bir sayı değil, bir *değer alanı*: örneklendiği her konumda ayrı bir çekiliş, her biri aynı **Min + k·Step** serisine oturmuş. Bir alan olduğundan, yalnızca **alana duyarlı girişlere** bağlanır (konum başına örnekleyenler — ipucuna bak); sıradan bir sayı girişine bağlarsanız sayı olarak okunmaz. Her çekiliş konumunun **dizinine** bağlıdır, bu yüzden alan deterministiktir — **Seed**, **Min**, **Max** veya **Step** değişene kadar aynı konum her zaman aynı seçimi alır ve seçim, herhangi bir dönüşüm boyunca konumu izler.

> [!TIP]
> **Per-Point**'i alana duyarlı bir girişe — konum başına bir kez örneklenen bir girişe — bağlayın, her kopyayı bağımsız olarak değiştirmek için: bir [Yerleştir](nodes-transform)/PlaceVariant **Index**'i, bir [Döndür](nodes-transform) **Angle**'ı, bir [Çember](nodes-primitives) **Radius**'u. Paylaşılan tek bir rastgele sayı için **Value**'yu bağlayın.

## İlgili

- [Görüntü Örnekleme](node-image-sample) · [Eğri Eşleyici](node-graph-mapper) — bir değer alanı kurmanın rastgele çekiliş yerine bir görüntüyle yönlendirilen diğer yolları.
- [Alana duyarlı düğümler](field-nodes) — hangi girişlerin bir alan okuyabildiği · [Yarım ton hattı](pipeline)
