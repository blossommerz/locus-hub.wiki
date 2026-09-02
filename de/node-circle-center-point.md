<!-- breadcrumb -->
[Home](Home) › [Primitive](nodes-primitives) › Kreis: Zentrum + Punkt

‹ Vorheriges Thema: [Strahl](node-ray) | Nächstes Thema: [Kreis: Zentrum + Radius](node-circle-center-radius) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-center-point.png" width="60" alt="Kreis: Zentrum + Punkt-Knoten-Icon">&nbsp;&nbsp;&nbsp;Kreis: Zentrum + Punkt (Knoten)</h1>

*Ein Kreis an jedem Zentrum, durch einen zweiten Punkt darauf — der Radius ist der Abstand zwischen ihnen.*

<p align="center"><a href="../images/de/diagrams/node-circle-center-point-effect.png"><img src="../images/de/diagrams/node-circle-center-point-effect.png" width="340" alt="Ein Kreis, erzeugt aus einem Zentrum und einem Punkt darauf; Akzentfarbe, mit gestrichelter Radius-Speiche."></a></p>

<p align="center"><a href="../images/de/diagrams/node-circle-center-point.png"><img src="../images/de/diagrams/node-circle-center-point.png" width="334" alt="Kreis: Zentrum + Punkt-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Kreis: Zentrum + Punkt

Gib ihm ein Zentrum und einen Punkt, der auf dem Kreis liegt, und er zeichnet den Kreis, der durch diesen Punkt verläuft — sodass der Radius den beiden Punkten folgt, während sie sich bewegen, ohne dass eine Zahl nötig ist. Verdrahte Listen von Zentren und Auf-Kreis-Punkten, und er paart sie index-für-index, ein Kreis pro Paar. Für einen Radius, der durch eine Zahl, einen Bogen oder ein Wert-Feld festgelegt wird, nutze stattdessen [Kreis: Zentrum + Radius](node-circle-center-radius).

## Eingänge

- **Zentrum** (Punkt) — das Zentrum des Kreises.
- **Auf Kreis** (Punkt) — ein Punkt, durch den der Kreis verläuft; sein Abstand zum Zentrum ist der Radius.

## Ausgänge

- **Geometrie** (Region) — ein Kreis pro Zentrum/Punkt-Paar.

## Siehe auch

- **In der Modellieransicht:** [Kreis](draw-circle) — denselben Kreis direkt auf der Zeichenfläche zeichnen.
