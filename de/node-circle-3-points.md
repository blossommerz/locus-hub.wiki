<!-- breadcrumb -->
[Home](Home) › [Primitive](nodes-primitives) › Kreis: 3 Punkte

‹ Vorheriges Thema: [Kreis: Zentrum + Radius](node-circle-center-radius) | Nächstes Thema: [Bogen](node-arc) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-3-points.png" width="60" alt="Kreis: 3 Punkte-Knoten-Icon">&nbsp;&nbsp;&nbsp;Kreis: 3 Punkte (Knoten)</h1>

*Der Kreis durch drei Punkte — der Umkreis.*

<p align="center"><a href="../images/de/diagrams/node-circle-3-points-effect.png"><img src="../images/de/diagrams/node-circle-3-points-effect.png" width="340" alt="Der eindeutige Kreis durch drei Eingangspunkte, in Akzentfarbe gezeichnet."></a></p>

<p align="center"><a href="../images/de/diagrams/node-circle-3-points.png"><img src="../images/de/diagrams/node-circle-3-points.png" width="334" alt="Kreis: 3 Punkte-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Kreis: 3 Punkte

Gib ihm drei Punkte, und er findet den einen Kreis, der durch alle drei verläuft — den Umkreis des Dreiecks, das sie bilden. Er paart die drei Punktlisten index-für-index, sodass ein Tripel aus Punktlisten einen Kreis pro Index ergibt. Drei Punkte auf einer geraden Linie haben keinen Kreis durch sich, daher erzeugt ein kollineares Tripel an diesem Index nichts.

## Eingänge

- **Punkt 1** (Punkt) — der erste Punkt, durch den der Kreis verläuft.
- **Punkt 2** (Punkt) — der zweite Punkt, durch den der Kreis verläuft.
- **Punkt 3** (Punkt) — der dritte Punkt, durch den der Kreis verläuft.

## Ausgänge

- **Geometrie** (Region) — der Kreis durch jedes Punktetripel.

## Siehe auch

- **In der Modellieransicht:** [Kreis durch 3 Punkte](draw-circle-3) — denselben Kreis direkt auf der Zeichenfläche zeichnen.
