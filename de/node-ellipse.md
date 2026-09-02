<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Ellipse

‹ Zurück: [Bogen](node-arc) | Weiter: [Elliptischer Bogen](node-elliptical-arc) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-ellipse.png" width="60" alt="Ellipse – Knotensymbol">&nbsp;&nbsp;&nbsp;Ellipse (Knoten)</h1>

*Eine gefüllte Ellipse aus einem Zentrum und zwei Achsenpunkten.*

<p align="center"><a href="../images/de/diagrams/node-ellipse-effect.png"><img src="../images/de/diagrams/node-ellipse-effect.png" width="420" alt="Eine Ellipse aus Zentrum-, Hauptachsen- und Nebenachsenpunkten; akzentfarben, mit gestrichelten Achsen."></a></p>

<p align="center"><a href="../images/de/diagrams/node-ellipse.png"><img src="../images/de/diagrams/node-ellipse.png" width="334" alt="Ellipse – Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Ellipse

Ein Zentrum plus ein Punkt auf der langen Achse und ein Punkt auf der kurzen Achse definieren die Ellipse — die beiden Achsenpunkte geben ihre zwei Radien, und die Richtung des Hauptachsenpunkts legt die Neigung fest, sodass eine Ellipse in jedem Winkel geneigt sein kann. Sie paart die drei Punktlisten index-für-index, eine Ellipse pro Tripel. Für ein offenes Stück einer Ellipse statt der ganzen geschlossenen Form, verwende [Elliptischer Bogen](node-elliptical-arc).

## Eingänge

- **Zentrum** (Punkt) — das Zentrum der Ellipse.
- **Hauptachse** (Punkt) — ein Punkt auf der langen Achse; sein Abstand vom Zentrum ist der Hauptradius, und seine Richtung legt die Neigung fest.
- **Nebenachse** (Punkt) — ein Punkt auf der kurzen Achse; sein Abstand vom Zentrum ist der Nebenradius.

## Ausgänge

- **Geometrie** (Region) — eine Ellipse pro Punkt-Tripel.

## Siehe auch

- **In der Modellansicht:** [Ellipse](draw-ellipse) — dieselbe Ellipse direkt auf der Leinwand zeichnen.
