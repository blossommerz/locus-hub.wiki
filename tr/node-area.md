<!-- breadcrumb -->
[Ana Sayfa](Home) › [Veri](nodes-data) › Alan

‹ Önceki: [Yarıçap](node-radius) | Sonraki: [Seri](node-series) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- diagrams DONE 2026-08-20: node-area-effect.png (build_node_effects.mjs 'area') + node-area.png card (build_batch.py; spec added to diagram_specs.json). Still pending: ../images/icons/node-area.png (icon — Blossom to draw). -->
<h1><img src="../images/icons/node-area.png" width="60" alt="Alan düğümü simgesi">&nbsp;&nbsp;&nbsp;Alan (düğüm)</h1>

*Girdi bölgelerinin toplam kapladığı alan — delikler çıkarılır, yaylar tam hesaplanır. [Uzunluk](node-length) düğümünün alan ikizi.*

<p align="center"><a href="../images/tr/diagrams/node-area-effect.png"><img src="../images/tr/diagrams/node-area-effect.png" width="440" alt="Bir kesik yeri olan bir bölge, kapladığı alan vurgu renginde milimetrekare cinsinden bir değer olarak okunuyor."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-area.png"><img src="../images/tr/diagrams/node-area.png" width="334" alt="Alan düğümü şeması"></a></p>

**Kategori:** [Veri](nodes-data) · **Ekle menüsü:** Veri ▸ Alan


## Girişler

- **Geometri** (herhangi) — ölçülecek bölge geometrisi.

## Çıkışlar

- **Alan** (sayı) — girdi bölgelerinin toplam kapladığı alan, **milimetrekare (mm²)** cinsinden. (Düğüm geometrisi her zaman milimetre cinsindendir, dolayısıyla alan da mm² olarak çıkar.)

## Alan neyi ölçer

**Alan**, geometrideki her **kapalı** konturun kapladığı alanı, eğriler için tam hesaplama yaparak toplar:

- **Delikler çıkarılır.** Kesikleri olan bir bölge gerçek malzeme alanını bildirir — iç döngüler ters yönde sarıldığından toplamdan çıkarılır.
- **Yaylar tam hesaplanır.** Yay kenarlı bölgeler bir çokgen yaklaşıklığı değil, gerçek yay alanı kullanır.
- **Açık konturlar ve serbest noktalar hiçbir katkı sağlamaz** — alanı olan yalnızca kapalı bölgelerdir.
