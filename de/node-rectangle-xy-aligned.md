<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Rechteck: XY-ausgerichtet

‹ Vorherige: [Elliptischer Bogen](node-elliptical-arc) | Nächste: [Rechteck: Gerichtet](node-rectangle-directed) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rectangle-xy-aligned.png" width="60" alt="Rechteck: XY-ausgerichtet-Knotensymbol">&nbsp;&nbsp;&nbsp;Rechteck: XY-ausgerichtet (Knoten)</h1>

*Ein achsenparalleles Rechteck aus zwei gegenüberliegenden Ecken.*

<p align="center"><a href="../images/de/diagrams/node-rectangle-xy-aligned-effect.png"><img src="../images/de/diagrams/node-rectangle-xy-aligned-effect.png" width="400" alt="Ein achsenparalleles Rechteck aus zwei diagonal gegenüberliegenden Eckpunkten, in Akzentfarbe gezeichnet."></a></p>

<p align="center"><a href="../images/de/diagrams/node-rectangle-xy-aligned.png"><img src="../images/de/diagrams/node-rectangle-xy-aligned.png" width="334" alt="Rechteck: XY-ausgerichtet-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Rechteck: XY-ausgerichtet

Zwei diagonal gegenüberliegende Ecken legen ein aufrechtes Rechteck fest, dessen Seiten entlang X und Y verlaufen — die Ecken bestimmen seine Breite und Höhe, und es kippt nie. Es paart die beiden Eckenlisten index-für-index, ein Rechteck pro Paar. Für ein Rechteck, das in jedem Winkel stehen kann, verwende [Rechteck: Gerichtet](node-rectangle-directed).

## Eingänge

- **Ecke** (Punkt) — eine Ecke.
- **Gegenüber** (Punkt) — die diagonal gegenüberliegende Ecke.

## Ausgänge

- **Geometrie** (Region) — ein Rechteck pro Eckenpaar.

## Siehe auch

- **In der Modellierungsansicht:** [Rechteck (XY-ausgerichtet)](draw-rect-xy) — zeichne dasselbe Rechteck direkt auf der Zeichenfläche.
