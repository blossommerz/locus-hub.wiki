<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Maß: Winkel

‹ Zurück: [Maß: Linear](node-dimension-linear) | Weiter: [Maß: Radial](node-dimension-radial) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-angle.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-angle.png" width="60" alt="Maß: Winkel – Knotensymbol">&nbsp;&nbsp;&nbsp;Maß: Winkel (Knoten)</h1>

*Ein Winkelmaß aus drei Punkten — Scheitel plus zwei Schenkel.*

<p align="center"><img src="../images/de/diagrams/node-dimension-angle.png" width="334" alt="Maß: Winkel – Knotendiagramm"></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Maß: Winkel

## Eingänge

- **Scheitel** (Punkt) — die Ecke, von der aus sich der Winkel öffnet.
- **Schenkel 1** (Punkt) / **Schenkel 2** (Punkt) — ein Punkt auf jedem Schenkel.
- **Radius** (beliebig, editierbar) — der Bogenradius (wie weit außen der Maßbogen gezeichnet wird). Verdrahte einen **Punkt**, und der Radius ist dessen Abstand vom Scheitel, oder gib eine **Zahl** oder ein Wert-**Feld** an.
- **Reflex** (boolesch) — verdrahte einen [Schalter](node-toggle), um den **Reflexwinkel** (> 180°) statt des kleineren Winkels zu messen.

## Ausgänge

- **Maß** (beliebig) — eine **Maß**-Nutzlast, materialisiert durch [Realisieren](node-realize). Es ist eine **Liste**, daher sammelt [Sammeln](node-collect) mehrere.

## Siehe auch

- **In der Modellansicht:** [Maß: Winkel](draw-dimension-angle) — dasselbe Maß von Hand zeichnen.
- [Pfeilstil](node-arrow-style) — die Pfeilspitzen des Bogens festlegen.
- [Maße](dimensions) — Messen, Gestalten und Export.
