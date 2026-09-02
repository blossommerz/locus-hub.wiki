<!-- breadcrumb -->
[Start](Home) › [Kombinieren](nodes-combine) › Aufteilen (Manuell)

‹ Vorherige: [Aufteilen (Backen)](node-split) | Nächste: [Schnittpunkte](node-intersection-points) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-split-manual.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-split-manual.png" width="60" alt="Aufteilen (Manuell)-Knotensymbol">&nbsp;&nbsp;&nbsp;Aufteilen (Manuell) (Knoten)</h1>

*Wie Aufteilen, läuft aber nur, wenn sein Auslöser feuert — parkt das Ergebnis zwischen den Impulsen, für schwere Zerlegungen.*

<p align="center"><a href="../images/de/diagrams/node-split-manual.png"><img src="../images/de/diagrams/node-split-manual.png" width="334" alt="Aufteilen (Manuell)-Knotendiagramm"></a></p>

**Kategorie:** [Kombinieren](nodes-combine) · **Hinzufügen-Menü:** Kombinieren ▸ Aufteilen (Manuell)

## Eingänge

- **Ausführen** (Auslöser) — ein Impuls, der die Zerlegung einmal ausführt. Verdrahte einen [Knopf](node-button) hinein und drücke ihn zum Neuberechnen.
- **Regionen** (Region) — die zu zerlegenden Regionen, genau wie [Aufteilen](node-split) sie nimmt.

## Ausgänge

- **Region** (Region) — die zerlegten Flächen des letzten Durchlaufs, jede ihre eigene Gruppe.

## Warum eine manuelle Version

Die Geometrie ist identisch mit [Aufteilen](node-split) — sie erzeugt jede disjunkte Fläche. Der Unterschied ist, *wann* sie berechnet. Eine vollständige Zerlegung über Hunderte überlappender Regionen ist aufwendig, und du willst nicht, dass sie jedes Mal neu löst, wenn sich ein unverwandter Eingang regt.

Aufteilen (Manuell) wartet. Es rechnet nur neu, wenn sein **Ausführen**-Auslöser pulst, und hält (parkt) das vorherige Ergebnis die übrige Zeit. Baue den Rest deines Graphen frei auf, dann drücke den [Knopf](node-button), wenn du bereit bist, für die Zerlegung zu bezahlen.

Für das Bild dessen, was die Zerlegung erzeugt, siehe [Aufteilen](node-split).

## Verwandt

- [Aufteilen (Backen)](node-split) — die Standardversion, und das Effektdiagramm
- [Knopf](node-button) — die Impulsquelle, die Ausführen antreibt
- [Regionen & Booleans](regions-booleans) — die Booleans-Übersicht
