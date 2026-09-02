<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Quadrat

‹ Vorherige: [Rechteck: Gerichtet](node-rectangle-directed) | Nächste: [Polygon](node-polygon) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-square.png" width="60" alt="Quadrat-Knotensymbol">&nbsp;&nbsp;&nbsp;Quadrat (Knoten)</h1>

*Ein Quadrat aus einer Seite — zwei benachbarten Ecken.*

<p align="center"><a href="../images/de/diagrams/node-square-effect.png"><img src="../images/de/diagrams/node-square-effect.png" width="400" alt="Ein Quadrat aus zwei benachbarten Eckpunkten, Akzentfarbe, mit einer Rechtwinkelmarkierung."></a></p>

<p align="center"><a href="../images/de/diagrams/node-square.png"><img src="../images/de/diagrams/node-square.png" width="334" alt="Quadrat-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Quadrat

Gib ihm zwei benachbarte Ecken — eine Seite des Quadrats — und es baut das vollständige Quadrat auf dieser Kante. Die Seitenlänge ist der Abstand zwischen den beiden Ecken, und die Ausrichtung des Quadrats folgt der Kante, sodass ein Kippen der Ecken das Quadrat mitkippt. Es paart die beiden Ecklisten index-für-index, ein Quadrat pro Paar.

## Eingänge

- **Ecke 1** (Punkt) — ein Ende einer Seite.
- **Ecke 2** (Punkt) — die benachbarte Ecke; der Abstand zwischen beiden ist die Seitenlänge.

## Ausgänge

- **Geometrie** (Region) — ein Quadrat pro Eckenpaar.

## Verwandt

- **Im Modellierfenster:** [Quadrat](draw-square) — zeichne dasselbe Quadrat direkt auf der Zeichenfläche.
