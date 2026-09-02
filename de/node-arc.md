<!-- breadcrumb -->
[Home](Home) › [Primitive](nodes-primitives) › Bogen

‹ Vorheriges Thema: [Kreis: 3 Punkte](node-circle-3-points) | Nächstes Thema: [Ellipse](node-ellipse) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-arc.png" width="60" alt="Bogen-Knoten-Icon">&nbsp;&nbsp;&nbsp;Bogen (Knoten)</h1>

*Ein Kreisbogen aus einem Zentrum, einem Startpunkt und einem Endpunkt.*

<p align="center"><a href="../images/de/diagrams/node-arc-effect.png"><img src="../images/de/diagrams/node-arc-effect.png" width="400" alt="Ein Bogen, erzeugt aus Zentrum, Start und Ende; Akzentfarbe, mit gestrichelten Radius-Speichen."></a></p>

<p align="center"><a href="../images/de/diagrams/node-arc.png"><img src="../images/de/diagrams/node-arc.png" width="334" alt="Bogen-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Bogen

Der Bogen ist das Stück eines Kreises mit Zentrum am **Zentrum**-Punkt, das vom **Start**-Punkt zum **Ende**-Punkt verläuft. Der Radius ist der Abstand Zentrum-zu-Start; der Endpunkt legt fest, wo der Bogen aufhört. Er paart die drei Punktlisten index-für-index, ein Bogen pro Tripel. Anders als die geschlossenen Kreis-Knoten ist seine Ausgabe eine offene **Kurve**.

## Eingänge

- **Zentrum** (Punkt) — das Zentrum des zugrunde liegenden Kreises.
- **Start** (Punkt) — wo der Bogen beginnt; sein Abstand zum Zentrum ist der Radius.
- **Ende** (Punkt) — die Richtung, in die der Bogen schwenkt, wo er endet.

## Ausgänge

- **Bogen** (Kurve) — ein offener Bogen pro Punktetripel.

## Siehe auch

- **In der Modellieransicht:** [Bogen](draw-arc) — denselben Bogen direkt auf der Zeichenfläche zeichnen.
