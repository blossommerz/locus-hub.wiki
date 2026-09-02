<!-- breadcrumb -->
[Ana Sayfa](Home) › [Birleştir](nodes-combine) › Ayır (Elle)

‹ Önceki: [Ayır (Pişir)](node-split) | Sonraki: [Kesişim noktaları](node-intersection-points) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-split-manual.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-split-manual.png" width="60" alt="Ayır (Elle) düğüm simgesi">&nbsp;&nbsp;&nbsp;Ayır (Elle) (düğüm)</h1>

*Ayır, ama yalnızca tetikleyicisi ateşlendiğinde — ağır parçalamalar için sonucu darbeler arasında bekletir.*

<p align="center"><a href="../images/tr/diagrams/node-split-manual.png"><img src="../images/tr/diagrams/node-split-manual.png" width="334" alt="Ayır (Elle) düğüm şeması"></a></p>

**Kategori:** [Birleştir](nodes-combine) · **Ekle menüsü:** Birleştir ▸ Ayır (Elle)

## Girişler

- **Çalıştır** (tetikleyici) — parçalamayı bir kez çalıştıran bir darbe. Yeniden hesaplamak için içine bir [Düğme](node-button) bağlayın ve basın.
- **Bölgeler** (bölge) — parçalanacak bölgeler, tam olarak [Ayır](node-split) düğümünün aldığı gibi.

## Çıkışlar

- **Bölge** (bölge) — son çalıştırmadan parçalanmış yüzler, her biri kendi grubunda.

## Neden elle bir sürüm

Geometri [Ayır](node-split) ile birebir aynıdır — her ayrık yüzü üretir. Fark, *ne zaman* hesapladığıdır. Yüzlerce örtüşen bölge üzerinde tam bir parçalama ağırdır ve ilgisiz bir giriş her seğirdiğinde yeniden çözülmesini istemezsiniz.

Ayır (Elle) bekler. Yalnızca **Çalıştır** tetikleyicisi darbe verdiğinde yeniden hesaplar, geri kalan zamanda önceki sonucu tutar (park eder). Grafiğinizin geri kalanını serbestçe kurun, sonra parçalamanın bedelini ödemeye hazır olduğunda [Düğme](node-button)'ye basın.

Parçalamanın ne ürettiğine dair görsel için bkz. [Ayır](node-split).

## İlgili

- [Ayır (Pişir)](node-split) — standart sürüm, ve efekt şeması
- [Düğme](node-button) — Çalıştır'ı süren darbe kaynağı
- [Bölgeler ve mantıksal işlemler](regions-booleans) — mantıksal işlemler genel bakışı
