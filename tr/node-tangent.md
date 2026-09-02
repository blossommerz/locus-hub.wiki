<!-- breadcrumb -->
[Ana Sayfa](Home) › [Yapı](nodes-construct) › Teğet

‹ Önceki: [Açıortay](node-angle-bisector) | Sonraki: [Orta Nokta](node-midpoint) ›

# Düğüm Kütüphanesi

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-tangent.png" width="60" alt="Teğet düğümü simgesi">&nbsp;&nbsp;&nbsp;Teğet (düğüm)</h1>

*Bir noktadan bir çembere teğet doğru; Side anahtarı ikisinden hangisini seçer.*

<p align="center"><a href="../images/tr/diagrams/node-tangent-effect.png"><img src="../images/tr/diagrams/node-tangent-effect.png" width="480" alt="Bir çember ve dış bir From noktası; düğüm çembere değen teğet doğruyu çizer, yarıçapın onunla buluştuğu yerde bir dik açı işaretiyle. Diğer Side'ın teğeti hayalet olarak gösterilir."></a></p>

<p align="center"><a href="../images/tr/diagrams/node-tangent.png"><img src="../images/tr/diagrams/node-tangent.png" width="334" alt="Teğet düğümü diyagramı"></a></p>

**Kategori:** [Yapı](nodes-construct) · **Ekle menüsü:** Yapı ▸ Teğet


## Girişler

- **From** (nokta) — teğetin başladığı dış nokta.
- **Circle** (bölge) — doğrunun değdiği çember veya yay.
- **Side** (açık/kapalı) — iki teğetten hangisinin seçileceğini belirler; aşağıya bakın.

## Çıkışlar

- **Tangent** (eğri) — noktadan çembere teğet doğru.

## Circle girişi

**Circle**, bağladığınız geometride bulduğu ilk **çember veya yayı** okur — tam bir çember ya da herhangi bir yay, merkezini ve yarıçapını katkıda bulunur. O çemberin içinde veya üzerinde duran bir **From** noktasının teğeti yoktur ve atlanır.

## Side anahtarı

Herhangi bir dış noktadan bir çembere **iki** teğet doğru vardır — her taraftan biri değer. Düğüm bunlardan yalnızca birini çizer ve **Side** hangisinin olduğunu seçer:

- **kapalı** (varsayılan) — saat yönünün tersi taraftaki teğet (+φ değme noktası).
- **açık** — diğeri (−φ tarafı).

Diğer teğete geçmek için anahtarı çevirin; **Side**'ı grafiğin başka bir yerinden yönlendirmek, ya da her ikisini de taramak için bir [Toggle](node-toggle) düğümünü **Side**'a bağlayın. (Modelleme [Teğet](construct-tangent) aracında tarafı, teğet noktasını sürükleyerek seçersiniz — bu anahtar, düğümün onun yerine geçenidir.)

## İlgili

- **Modelleme görünümünde:** [Teğet](construct-tangent) — aynı teğeti doğrudan tuval üzerinde kurun.
