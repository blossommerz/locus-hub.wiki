<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Polygon

‹ Vorherige: [Quadrat](node-square) | Nächste: [Raster](node-grid) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-polygon.png, ../images/de/diagrams/node-polygon.png -->
<h1><img src="../images/icons/node-polygon.png" width="60" alt="Polygon-Knotensymbol">&nbsp;&nbsp;&nbsp;Polygon (Knoten)</h1>

*Eine geschlossene, gefüllte Region durch eine geordnete Liste von Punkten.*

<p align="center"><a href="../images/de/diagrams/node-polygon-effect.png"><img src="../images/de/diagrams/node-polygon-effect.png" width="440" alt="Der Polygon-Knoten verbindet eine geordnete Punktliste — 1 bis 5 — mit geraden Segmenten und schließt das letzte zurück zum ersten, wodurch eine gefüllte Region entsteht. Die Reihenfolge der Punkte bestimmt die Form."></a></p>

<p align="center"><a href="../images/de/diagrams/node-polygon.png"><img src="../images/de/diagrams/node-polygon.png" width="334" alt="Polygon-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Polygon

Polygon verbindet eine geordnete Liste von **Punkten** zu einer geschlossenen, gefüllten **Region** — jeder Punkt zum nächsten mit einem geraden Segment, und der letzte zurück zum ersten. Verdrahte eine Punktmenge direkt hinein, oder [sammle](node-collect) zuerst mehrere Punkte. Weniger als drei Punkte erzeugt nichts.

## Eingänge

- **Punkte** (Punkt) — die geordneten Ecken des Polygons, als **eine Liste** auf einem einzigen Draht genommen. Die Listenreihenfolge *ist* die Eckenreihenfolge: Polygon läuft sie 1 → 2 → 3 → … → letzte ab und schließt die letzte zurück zur ersten, sodass ein Neuordnen der Punkte das Polygon neu formt. Alles, was bereits eine Liste von Punkten ausgibt — ein [Raster](node-grid), eine Zerlegung, ein Punktfeld — wird direkt hineinverdrahtet. Einzelne [Punkt](node-point)-Knoten geben jeweils einen *einzelnen* Punkt aus, also führe sie, um ein Polygon aus separaten Punkten zu bauen, zuerst durch [Sammeln](node-collect), um sie in eine geordnete Liste zu sammeln, und verdrahte diese hinein. Weniger als drei Punkte erzeugt nichts.

## Ausgänge

- **Region** (Region) — die geschlossene gefüllte Form.

## Siehe auch

- [Region](node-region) — schließe vorhandene Kurven statt Punkte.
- [Primitive-Knoten](nodes-primitives)
