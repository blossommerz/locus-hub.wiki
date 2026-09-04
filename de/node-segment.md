<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Segment

‹ Vorherige: [Punkt: Polar](node-point-polar) | Nächste: [Linie](node-line) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-segment.png" width="60" alt="Segment-Knotensymbol">&nbsp;&nbsp;&nbsp;Segment (Knoten)</h1>

*Eine endliche Kante zwischen zwei Punkten — verdrahte eine Liste von Punkten mit einem einzelnen Punkt für eine Liste von Segmenten.*

<p align="center"><a href="../images/de/diagrams/node-segment-effect.png"><img src="../images/de/diagrams/node-segment-effect.png" width="460" alt="Ein einzelner gemeinsamer Punkt mit einer Liste von drei Punkten; ein Segment verläuft vom gemeinsamen Punkt zu jedem Listenpunkt — ein Fächer aus drei Segmenten."></a></p>

<p align="center"><a href="../images/de/diagrams/node-segment.png"><img src="../images/de/diagrams/node-segment.png" width="334" alt="Segment-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Segment


## Eingänge

- **Anfang** (Punkt) — der Punkt, an dem das Segment beginnt.
- **Ende** (Punkt) — der Punkt, an dem das Segment endet.

Punktlisten werden index-für-index gepaart. Verdrahte eine *Liste* von Punkten in die eine Seite und einen *einzelnen* Punkt in die andere, und dieser einzelne Punkt wird mit jedem Punkt der Liste geteilt — ein Segment pro Listeneintrag.

## Ausgänge

- **Segment** (Kurve) — die endliche gerade Kante zwischen den beiden Punkten — ein einzelnes Segment, oder eine Liste von Segmenten, wenn eine Liste verdrahtet ist.

## Verwandt

- **Im Modellierfenster:** [Segment](draw-segment) — zeichne dasselbe Segment direkt auf der Zeichenfläche.
