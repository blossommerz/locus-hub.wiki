<!-- breadcrumb -->
[Home](Home) › [Konstruieren](nodes-construct) › Winkelhalbierende

‹ Vorheriges Thema: [Mittelsenkrechte](node-perpendicular-bisector) | Nächstes Thema: [Tangente](node-tangent) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-angle-bisector.png" width="60" alt="Winkelhalbierende-Knoten-Icon">&nbsp;&nbsp;&nbsp;Winkelhalbierende (Knoten)</h1>

*Halbiert einen Winkel: Scheitel + zwei Schenkel (Punkte oder Segmente/Strahlen/Linien).*

<p align="center"><a href="../images/de/diagrams/node-angle-bisector-effect.png"><img src="../images/de/diagrams/node-angle-bisector-effect.png" width="620" alt="Zwei Abbildungen. Links, Linie (Standard): ein Scheitel mit zwei Schenkeln und die Akzent-Halbierende als volle Linie gezeichnet, die beidseitig durch den Scheitel läuft; gleiche Winkelmarkierungen zeigen, dass die beiden Hälften gleich sind. Rechts, Nur Strahl: derselbe Winkel, aber die Halbierende ist ein am Scheitel verankerter Strahl, der nur vorwärts verläuft."></a></p>

<p align="center"><a href="../images/de/diagrams/node-angle-bisector.png"><img src="../images/de/diagrams/node-angle-bisector.png" width="334" alt="Winkelhalbierende-Knotendiagramm"></a></p>

Zwei Linien ohne Scheitel halbieren ihre Kreuzung. Der Schalter „Nur Strahl" gibt statt einer vollen Linie einen Strahl vom Scheitel aus.

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Winkelhalbierende


## Eingänge

- **Scheitel** (Punkt) — der Eckpunkt, an dem die Halbierende sitzt (in der Zweilinien-Form ignoriert).
- **Schenkel 1** (beliebig) — der erste Schenkel, als Punkt oder als Linie/Strahl/Segment.
- **Schenkel 2** (beliebig) — der zweite Schenkel, als Punkt oder als Linie/Strahl/Segment.
- **Nur Strahl** (an/aus) — statt einer vollen Linie einen vorwärtsgerichteten Strahl vom Scheitel ausgeben.

## Ausgänge

- **Linie** (Kurve) — die halbierende Linie (oder der Strahl, bei eingeschaltetem Nur Strahl).

## Zwei Wege, die Schenkel anzugeben

**Schenkel 1** und **Schenkel 2** sind vom Typ *beliebig*, und der Knoten hat zwei Formen, je nachdem, was sie sind:

- **Zwei Punkte + ein Scheitel** — die Halbierende sitzt am Scheitel und teilt den Winkel zwischen den Richtungen Scheitel→Schenkel 1 und Scheitel→Schenkel 2. (Punktlisten paaren sich index-für-index.)
- **Zwei Linien / Strahlen / Segmente, ohne Scheitel** — die Halbierende verläuft durch die Kreuzung der beiden Linien; der Scheitel-Eingang wird ignoriert. (Parallele Linien halbieren zur Linie mittig zwischen ihnen.)
- **Gemischt** — ein Linienschenkel und ein Punktschenkel, mit einem Scheitel — jeder Schenkel trägt eine Richtung nach außen vom Scheitel bei, und die Halbierende sitzt am Scheitel.

Schalte **Nur Strahl** ein, um statt einer vollen Linie einen Strahl vom Anker auszugeben.

## Siehe auch

- **In der Modellieransicht:** [Winkelhalbierende](construct-angle-bisector) — dieselbe Winkelhalbierende direkt auf der Zeichenfläche konstruieren.
