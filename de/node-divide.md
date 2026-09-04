<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Teilen

‹ Zurück: [Mittelpunkt](node-midpoint) | Weiter: [Punkt auf Kurve](node-point-on-curve) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-divide.png" width="60" alt="Teilen – Knotensymbol">&nbsp;&nbsp;&nbsp;Teilen (Knoten)</h1>

*Die n−1 Punkte, die jede A→B-Spanne in n gleiche Teile teilen (Teile ist editierbar; paart Listen index-für-index). Funktioniert auch mit einem Bogen oder Kreis, der in Segment verdrahtet ist.*

<p align="center"><a href="../images/de/diagrams/node-divide-effect.png"><img src="../images/de/diagrams/node-divide-effect.png" width="100%" alt="Teilen-Effekt: ein Segment von Punkt A zu Punkt B, geteilt in fünf gleiche Teile durch vier gleichmäßig verteilte Punkte."></a></p>

<p align="center"><a href="../images/de/diagrams/node-divide.png"><img src="../images/de/diagrams/node-divide.png" width="334" alt="Teilen – Knotendiagramm"></a></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Teilen


## Eingänge

- **Segment** (Kurve) — ein Segment, Bogen oder Kreis, dessen Spanne geteilt wird; verdrahte dieses *oder* die beiden Punkte unten. Ein verdrahtetes Segment/Bogen/Kreis hat Vorrang vor Punkt A / Punkt B, und jedes verdrahtete gerade Segment, jeder Bogen und jeder Kreis wird geteilt. Ein offener Bogen legt seine n−1 inneren Punkte ab, genau wie eine gerade Spanne; ein voller Kreis hat keine Endpunkte, also bekommt er alle n Punkte, gleichmäßig verteilt ab seinem Startwinkel gegen den Uhrzeigersinn.
- **Punkt A** (Punkt) / **Punkt B** (Punkt) — die Endpunkte der Spanne, verwendet, wenn kein Segment verdrahtet ist. Punktlisten werden index-für-index gepaart; ein einzelner Punkt auf einer Seite wird mit jedem Punkt auf der anderen geteilt.
- **Teile** (beliebig) — in wie viele gleiche Teile jede Spanne geteilt wird (editierbar, Vorgabe 4 → 3 innere Punkte). Nimmt eine Zahl oder ein Wert-Feld.

## Ausgänge

- **Punkte** (Punkt) — eine **Liste** von Punkten, kein einzelner: die n−1 inneren Teilungspunkte für jede Spanne, zu einer flachen Liste zusammengefasst (alle Spannen der Reihe nach). Teile ein Segment in 5 Teile, und du erhältst eine Liste von 4 Punkten. Um einen bestimmten Punkt herauszuziehen — die erste Teilung oder die mittlere — verdrahte dies in einen [Element bei Index](node-item-at-index)-Knoten und setze dessen **Index** (0-basiert: 0 ist der Punkt am nächsten zu A, in Richtung B gezählt). Alles Nachgelagerte, das eine Punktliste akzeptiert (Platzieren, Polygon über [Sammeln](node-collect) usw.), kann die ganze Liste auf einmal nehmen.

## Siehe auch

- **In der Modellansicht:** [Teilen](construct-divide) — dieselben Teilungspunkte direkt auf der Leinwand konstruieren.
