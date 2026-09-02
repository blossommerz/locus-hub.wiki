<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Dreiecksraster

‹ Vorherige: [Raster](node-grid) | Nächste: [Konstruieren](nodes-construct) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-triangular-grid.png" width="60" alt="Dreiecksraster-Knotensymbol">&nbsp;&nbsp;&nbsp;Dreiecksraster (Knoten)</h1>

*Ein gleichseitiges Dreiecksgitter aus Punkten. (Auf der Zeichenfläche als **Tri Grid** angezeigt.)*

<p align="center"><a href="../images/de/diagrams/node-triangular-grid-effect.png"><img src="../images/de/diagrams/node-triangular-grid-effect.png" width="500" alt="Der Dreiecksraster-Knoten erzeugt ein gleichseitiges Dreiecksgitter: jede Reihe ist um einen halben Schritt versetzt und auf die gleichseitige Höhe gesetzt, sodass jede Zelle ein gleichseitiges Dreieck ist. Ein einzelner Abstand legt das gesamte Gitter fest. Der Segmente-Ausgang zeichnet die Gitterkanten in alle drei Richtungen."></a></p>

<p align="center"><a href="../images/de/diagrams/node-triangular-grid.png"><img src="../images/de/diagrams/node-triangular-grid.png" width="360" alt="Dreiecksraster-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Tri Grid

Wie [Raster](node-grid), aber mit einem **einzelnen** Abstand: jede Reihe ist um einen halben Schritt versetzt und auf die gleichseitige Höhe gesetzt, sodass jede Zelle ein gleichseitiges Dreieck ist. Wie Raster hat es **zwei Ausgänge**: **Punkte**, das nackte Gitter, und **Segmente**, die Gitterkanten in alle drei Richtungen.

## Eingänge

- **Anzahl X** (Zahl) — Punkte pro Reihe.
- **Anzahl Y** (Zahl) — Anzahl der Reihen.
- **Abstand** (Zahl) — der einzelne Schritt, in **mm**; sowohl die horizontale Teilung als auch (über die gleichseitige Höhe) der Reihenabstand leiten sich davon ab.

## Ausgänge

- **Punkte** (Punkt) — das nackte Dreiecksgitter.
- **Segmente** (Kurve) — die Gitterkanten, alle drei Richtungen.
