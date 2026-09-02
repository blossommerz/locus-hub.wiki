<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Mittelsenkrechte

‹ Vorherige: [Parallele](node-parallel) | Nächste: [Winkelhalbierende](node-angle-bisector) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-perpendicular-bisector.png" width="60" alt="Mittelsenkrechte-Knotensymbol">&nbsp;&nbsp;&nbsp;Mittelsenkrechte (Knoten)</h1>

*Die Linie senkrecht zum Segment AB durch dessen Mittelpunkt.*

<p align="center"><a href="../images/de/diagrams/node-perpendicular-bisector-effect.png"><img src="../images/de/diagrams/node-perpendicular-bisector-effect.png" width="440" alt="Punkte A und B, verbunden durch Segment AB; der Knoten zeichnet die Linie durch den Mittelpunkt von AB im 90-Grad-Winkel dazu, mit gleichen Markierstrichen auf den beiden Hälften und einer Rechtwinkelmarkierung am Mittelpunkt."></a></p>

<p align="center"><a href="../images/de/diagrams/node-perpendicular-bisector.png"><img src="../images/de/diagrams/node-perpendicular-bisector.png" width="334" alt="Mittelsenkrechte-Knotendiagramm"></a></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Mittelsenkrechte

Es gibt zwei Wege, ihm das zu halbierende Segment zu übergeben, und du verwendest **den einen oder den anderen**: verdrahte ein fertiges **Segment**, oder gib ihm die beiden Endpunkte als **Punkt A** und **Punkt B**. Ist ein Segment verdrahtet, hat es Vorrang und die beiden Punkteingänge werden ignoriert; ohne Verdrahtung an Segment greift der Knoten auf A und B zurück.

## Eingänge

- **Segment** (Kurve) — ein Segment (oder jede Geometrie mit geraden Segmenten), dessen Endpunkte das zu halbierende Segment festlegen. So gebaut, folgt die Mittelsenkrechte diesen Endpunkten, während sie sich bewegen. Jedes verdrahtete gerade Segment ergibt seine eigene Mittelsenkrechte.
- **Punkt A** (Punkt) / **Punkt B** (Punkt) — der Rückfall, nur verwendet, wenn kein Segment verdrahtet ist: die Mittelsenkrechte kreuzt den Mittelpunkt von A→B im rechten Winkel. Punktlisten werden index-für-index gepaart, eine Linie pro Paar.

## Ausgänge

- **Linie** (Kurve) — die Mittelsenkrechte.

## Siehe auch

- **In der Modellierungsansicht:** [Mittelsenkrechte](construct-perpendicular-bisector) — konstruiere dieselbe Mittelsenkrechte direkt auf der Zeichenfläche.
