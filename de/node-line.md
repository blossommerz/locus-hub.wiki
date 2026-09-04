<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Linie

‹ Vorherige: [Segment](node-segment) | Nächste: [Strahl](node-ray) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-line.png" width="60" alt="Linie-Knotensymbol">&nbsp;&nbsp;&nbsp;Linie (Knoten)</h1>

*Die unendliche Linie durch zwei Punkte (eine lange Linie, kein endliches Segment) — verdrahte eine Liste von Punkten mit einem einzelnen Punkt für eine Liste von Linien.*

<p align="center"><a href="../images/de/diagrams/node-line-effect.png"><img src="../images/de/diagrams/node-line-effect.png" width="480" alt="Ein einzelner gemeinsamer Punkt mit einer Liste von drei Punkten; eine unendliche Linie verläuft durch den gemeinsamen Punkt und jeden Listenpunkt — ein Büschel aus drei Linien."></a></p>

<p align="center"><a href="../images/de/diagrams/node-line.png"><img src="../images/de/diagrams/node-line.png" width="334" alt="Linie-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Linie


## Eingänge

- **Punkt 1** (Punkt) — der erste Punkt, durch den jede Linie verläuft.
- **Punkt 2** (Punkt) — der zweite Punkt, durch den jede Linie verläuft.

Punktlisten werden index-für-index gepaart. Verdrahte eine *Liste* von Punkten in die eine Seite und einen *einzelnen* Punkt in die andere, und dieser einzelne Punkt wird mit jedem Punkt der Liste geteilt — eine Linie pro Listeneintrag. Ungleiche Listen, die beide länger als eins sind, werden auf die Länge der kürzeren Liste gepaart.

## Ausgänge

- **Linie** (Kurve) — die unendliche Linie durch jedes Punktpaar — eine einzelne Linie, oder eine Liste von Linien, wenn eine Liste verdrahtet ist.

## Siehe auch

- **In der Modellierungsansicht:** [Linie](draw-line) — zeichne dieselbe Linie direkt auf der Zeichenfläche.
