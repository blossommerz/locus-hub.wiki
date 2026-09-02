<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Nächster Punkt

‹ Vorherige: [Punkt auf Ellipse](node-point-on-ellipse) | Nächste: [Senkrechter Versatz](node-perpendicular-offset) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-nearest-point.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-nearest-point.png" width="60" alt="Nächster Punkt-Knotensymbol">&nbsp;&nbsp;&nbsp;Nächster Punkt (Knoten)</h1>

*Der eine Punkt aus einer Menge, der einem Zielort am nächsten liegt.*

<p align="center"><img src="../images/de/diagrams/node-nearest-point.png" width="334" alt="Nächster Punkt-Knotendiagramm"></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Nächster Punkt

## Eingänge

- **Punkte** (Punkt) — eine Menge von Punkten, aus der ausgewählt wird.
- **X** (Zahl, editierbar) / **Y** (Zahl, editierbar) — der Zielort.

## Ausgänge

- **Punkt** (Punkt) — der einzelne Punkt in der Menge, der (X, Y) am nächsten liegt. Leer, wenn die Menge leer ist.

## Wofür es gedacht ist

Wenn mehrere Punkte aus einem Knoten kommen, wählt Nächster Punkt den aus, den du wirklich meinst, indem du auf *wo* er sein soll zeigst. Sein Haupteinsatz ist das Auflösen einer Kreuzung: [Schnittpunkte](node-intersection-points) gibt **jede** Stelle zurück, an der sich zwei Objekte kreuzen, und ein Zielort wählt genau die eine Kreuzung aus, die du meinst — genau so, wie sich die Modellierungsansicht merkt, welche Kreuzung ein Schnittpunkt gewählt hat.

## Siehe auch

- [Schnittpunkte](node-intersection-points) — die übliche Quelle der Menge.
- [In Knoten umwandeln](convert-to-nodes) verwendet es, um die gewählte Kreuzung einer Konstruktion nachzubilden: Der Zielort ist die Saat, die das Original gespeichert hat, sodass der neu aufgebaute Punkt auf derselben Kreuzung landet.
