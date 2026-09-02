<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Nach Muster behalten

‹ Zurück: [Bereich behalten](node-keep-range) | Weiter: [Rechnen](node-math) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-keep-by-pattern.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-keep-by-pattern.png" width="60" alt="Nach Muster behalten – Knotensymbol">&nbsp;&nbsp;&nbsp;Nach Muster behalten (Knoten)</h1>

*Behält Elemente per Textmaske oder Indexliste; der Rest geht an Abgelehnt.*

<p align="center"><a href="../images/de/diagrams/node-keep-by-pattern.png"><img src="../images/de/diagrams/node-keep-by-pattern.png" width="334" alt="Nach Muster behalten – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Nach Muster behalten

## Eingänge

- **Geometrie** (beliebig) — die zu filternde Liste.
- **Muster** (beliebig) — eine **Textmaske** (verdrahte einen [Text](node-text)-Knoten hinein). Entweder eine wiederholende **0/1- oder T/F**-Maske, bei der 1/T = behalten (z. B. behält `100` jedes dritte Element), oder eine **kommagetrennte Liste von Indizes** zum Behalten (z. B. `0,2,5`; ein negativer Index zählt vom Ende).

## Ausgänge

- **Behalten** (beliebig) — die vom Muster ausgewählten Elemente.
- **Abgelehnt** (beliebig) — der Rest, live, damit du ihn gestalten oder wiederverwenden kannst.

## Wofür Nach Muster behalten gedacht ist

Das ausdrucksstärkste der Behalten-Knoten — du legst als **Text** genau fest, welche Elemente behalten werden. Eine kurze Maske **wiederholt sich** über die ganze Liste: `110` behält zwei, verwirft eines, behält zwei, verwirft eines und so weiter. Oder benenne exakte Positionen mit einer Indexliste wie `0,2,5`. Speise die Maske von einem [Text](node-text)-Knoten, der in **Muster** verdrahtet ist.

Greife darauf zurück, wenn die Auswahl kein einfacher Schritt ist ([Jedes N-te behalten](node-filter-by-index)) und kein zusammenhängender Block ([Bereich behalten](node-keep-range)) — wenn du eine beliebige, sich wiederholende oder von Hand ausgewählte Menge willst.

## Siehe auch

- [Text](node-text) — hält die Maskenzeichenkette, die du in Muster verdrahtest
- [Jedes N-te behalten](node-filter-by-index) — ein fester Schritt statt einer Maske
- [Bereich behalten](node-keep-range) — ein zusammenhängender Block statt einer Maske
- [Listen & Sammlungen](lists-collections) — wie eine Liste über eine Leitung reist
