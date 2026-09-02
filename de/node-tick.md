<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Markierung

‹ Vorherige: [Senkrechter Versatz](node-perpendicular-offset) | Nächste: [Maß: Linear](node-dimension-linear) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-tick.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-tick.png" width="60" alt="Markierung-Knotensymbol">&nbsp;&nbsp;&nbsp;Markierung (Knoten)</h1>

*Eine Markierung, zentriert auf einem Punkt, der auf einer Linie oder einem Kreis sitzt — ein kurzes Segment auf einer Linie, ein kurzer Bogen auf einem Kreis.*

<p align="center"><img src="../images/de/diagrams/node-tick.png" width="334" alt="Markierung-Knotendiagramm"></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Markierung

## Eingänge

- **Anker** (Punkt) — der Basispunkt auf dem Host, auf den die Markierung zentriert wird.
- **Host** (beliebig) — die Linie oder der Kreis, auf dem die Markierung reitet.
- **Länge** (Zahl, editierbar) — die Gesamtlänge der Markierung.

## Ausgänge

- **Markierung** (Kurve) — die Markierung:
  - bei einem **Linien**-Host ein kurzes **Segment** entlang der Linienrichtung, zentriert auf dem Anker;
  - bei einem **Kreis**-Host ein kurzer **Bogen** dieses Kreises, zentriert auf dem Winkel des Ankers (seine halbe Winkelspanne ist Länge ÷ 2 ÷ Radius).

## Verwandt

- **Im Modellierfenster:** die Markierungen, die mit [Lineal](draw-straightedge) und [Zirkel](draw-compass) gesetzt werden.
- [In Knoten umwandeln](convert-to-nodes) gibt dies für eine umgewandelte Markierung aus; **Länge** kommt als externer **Schieberegler** heraus — dieselbe Größe, die die Pfeiltasten auf der Zeichenfläche nudgen.
