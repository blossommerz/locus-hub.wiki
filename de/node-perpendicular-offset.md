<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Senkrechter Versatz

‹ Vorherige: [Nächster Punkt](node-nearest-point) | Nächste: [Markierung](node-tick) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-perpendicular-offset.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-perpendicular-offset.png" width="60" alt="Senkrechter Versatz-Knotensymbol">&nbsp;&nbsp;&nbsp;Senkrechter Versatz (Knoten)</h1>

*Ein Punkt, im rechten Winkel von einer Kante weggeschoben — von einem Basispunkt aus, senkrecht zur Linie a→b, um einen Abstand.*

<p align="center"><img src="../images/de/diagrams/node-perpendicular-offset.png" width="334" alt="Senkrechter Versatz-Knotendiagramm"></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Senkrechter Versatz

## Eingänge

- **Von** (Punkt) — der Basispunkt, von dem der Versatz ausgeht.
- **Kantenanfang** (Punkt) / **Kantenende** (Punkt) — die Kante **a→b**, deren Senkrechte die *Richtung* des Versatzes festlegt.
- **Griff** (Punkt) — optional. Wenn verdrahtet, ist der Versatzabstand der eigene senkrechte Abstand dieses Griffs von der a→b-Linie — der Fall des ziehbaren Breiten-Griffs, sodass du den Versatz durch Ziehen eines Punktes bemessen kannst.
- **Distanz** (Zahl, editierbar) — der Versatzabstand, wenn kein Griff verdrahtet ist.
- **Kantenlänge** (boolesch) — wenn an, folgt der Abstand der Live-Länge von a→b (sodass ein Quadrat beim Skalieren quadratisch bleibt); nur das **Vorzeichen** von Distanz bestimmt dann, welche Seite.

## Ausgänge

- **Punkt** (Punkt) — `Von` plus die Einheitssenkrechte von a→b mal der Distanz.

## Wie die Distanz bestimmt wird

Der Punkt ist `Von + perpUnit(a→b) · d`. Die Distanz `d` ist, in dieser Reihenfolge:

1. der **vorzeichenbehaftete senkrechte Abstand des Griffs** von der a→b-Linie, falls ein Griff verdrahtet ist;
2. sonst, mit aktivierter **Kantenlänge**, die vorzeichenbehaftete Länge von a→b (ihr Vorzeichen aus Distanz übernommen);
3. sonst die literale **Distanz**.

## Siehe auch

- **In der Modellierungsansicht:** die fernen Ecken eines [Rechtecks (gerichtet)](draw-rect-directed) und eines [Quadrats](draw-square) sind senkrechte Versätze von der Basiskante — dieser Knoten ist ihr Zwilling.
- [In Knoten umwandeln](convert-to-nodes) gibt ihn für die Ecke eines gerichteten Rechtecks oder Quadrats aus. Distanz bleibt dort ein fester Wert, kein Schieberegler — die Breite einer Ecke ist die des Rechtecks, kein freier Freiheitsgrad.
