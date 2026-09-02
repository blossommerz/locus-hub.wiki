<!-- breadcrumb -->
[Start](Home) › [Kombinieren](nodes-combine) › Region

‹ Vorherige: [Kombinieren](nodes-combine) | Nächste: [Vereinigung](node-union) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-region.png, ../images/de/diagrams/node-region.png -->
<h1><img src="../images/icons/node-region.png" width="60" alt="Region-Knotensymbol">&nbsp;&nbsp;&nbsp;Region (Knoten)</h1>

*Schließt eine Menge Kurven zu einer gefüllten Region — das Knoten-Gegenstück zum Region-Werkzeug des Modells.*

<p align="center"><a href="../images/de/diagrams/node-region-effect.png"><img src="../images/de/diagrams/node-region-effect.png" width="500" alt="Der Region-Knoten schließt eine Menge von Kurven, die sich Ende an Ende treffen, zu einer gefüllten Region, Bögen eingeschlossen (Bögen bleiben Bögen). Kurven, die sich nicht schließen — gezeigt als offenes Dach mit einer Lücke an einem Ende — werden verworfen: nicht geschlossen heißt nicht Region."></a></p>

<p align="center"><a href="../images/de/diagrams/node-region.png"><img src="../images/de/diagrams/node-region.png" width="334" alt="Region-Knotendiagramm"></a></p>

**Kategorie:** [Kombinieren](nodes-combine) · **Hinzufügen-Menü:** Kombinieren ▸ Region

Region nimmt lose **Kurven**, die du im Knotengraphen gebaut hast — Segmente und Bögen — und schließt die, die sich Ende an Ende treffen, zu einer gefüllten **Region**, sodass sie die Boolean-Knoten speisen können. Kurven müssen sich Ende an Ende verbinden; offene Läufe, die sich nicht schließen, werden verworfen, und **Bögen bleiben Bögen** (kein Abtasten). Es ist die Knotenform des [Region](regions-booleans)-Werkzeugs des Modells.

## Eingänge

- **Geometrie** (beliebig) — die zu schließenden Kurven.

## Ausgänge

- **Region** (Region) — die gefüllte(n) Region(en).

## Siehe auch

- **In der Modellierungsansicht:** [Region](combine-region) — baue dieselbe Region direkt auf der Zeichenfläche.
- [Vereinigung](node-union) · [Schnittmenge](node-intersect) · [Differenz](node-difference) — speise dies in die Booleans.
- [Regionen & Booleans](regions-booleans) · [Kombinieren-Knoten](nodes-combine)
