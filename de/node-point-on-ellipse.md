<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Punkt auf Ellipse

‹ Vorherige: [Punkt auf Kurve](node-point-on-curve) | Nächste: [Nächster Punkt](node-nearest-point) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-on-ellipse.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-on-ellipse.png" width="60" alt="Punkt auf Ellipse-Knotensymbol">&nbsp;&nbsp;&nbsp;Punkt auf Ellipse (Knoten)</h1>

*Ein Punkt auf einer Ellipse bei einem parametrischen Winkel — gegeben das Zentrum der Ellipse und ihre beiden Achsenpunkte.*

<p align="center"><img src="../images/de/diagrams/node-point-on-ellipse.png" width="334" alt="Punkt auf Ellipse-Knotendiagramm"></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Punkt auf Ellipse

## Eingänge

- **Zentrum** (Punkt) — das Zentrum der Ellipse.
- **Hauptachse** (Punkt) — der Endpunkt der Hauptachse; er legt einen Radius und die Drehung der Ellipse fest.
- **Nebenachse** (Punkt) — der Endpunkt der Nebenachse; er legt den anderen Radius fest.
- **Winkel** (Zahl, editierbar) — der parametrische Winkel im Bogenmaß.

## Ausgänge

- **Punkt** (Punkt) — der Punkt bei diesem Winkel auf der Ellipse. Punktlisten werden index-für-index gepaart.

## Warum die drei Punkte statt einer Kurve

Eine Ellipse wird nicht als analytische Kurve geführt, wie es bei einem Segment oder Kreis der Fall ist, sodass ein Punkt nicht einfach so auf ihr *reiten* kann, wie [Punkt auf Kurve](node-point-on-curve) auf den anderen reitet. Stattdessen baut dieser Knoten die Ellipse aus ihrem Zentrum und zwei Achsenpunkten neu auf und gibt den Punkt bei `Winkel` zurück — dieselbe Mathematik, die die Modellierungsansicht für einen Gleiter auf einer Ellipse verwendet.

## Siehe auch

- **In der Modellierungsansicht:** [Punkt auf Objekt](construct-point-on-object) auf einer Ellipse oder einem elliptischen Bogen.
- [Ellipse](node-ellipse) — baue die Ellipse, die diese Achsenpunkte beschreiben.
- [In Knoten umwandeln](convert-to-nodes) gibt dies für einen Gleiter auf einer Ellipse oder einem elliptischen Bogen aus; `Winkel` kommt als externer **Schieberegler** heraus.
