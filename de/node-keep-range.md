<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Bereich behalten

‹ Zurück: [Jedes N-te behalten](node-filter-by-index) | Weiter: [Nach Muster behalten](node-keep-by-pattern) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-keep-range.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-keep-range.png" width="60" alt="Bereich behalten – Knotensymbol">&nbsp;&nbsp;&nbsp;Bereich behalten (Knoten)</h1>

*Behält einen zusammenhängenden Lauf von Elementen nach Position; der Rest geht an Abgelehnt.*

<p align="center"><a href="../images/de/diagrams/node-keep-range.png"><img src="../images/de/diagrams/node-keep-range.png" width="334" alt="Bereich behalten – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Bereich behalten

## Eingänge

- **Geometrie** (beliebig) — die zu zerschneidende Liste.
- **Anfang** (Zahl, editierbar — Vorgabe 0) — der erste zu behaltende Index (0-basiert; **negativ zählt vom Ende**).
- **Anzahl** (Zahl, editierbar — Vorgabe 0) — wie viele Elemente ab Anfang behalten werden. **0 oder weniger behält bis zum Ende** der Liste.

## Ausgänge

- **Behalten** (beliebig) — der zusammenhängende Lauf von Anfang bis Anfang + Anzahl.
- **Abgelehnt** (beliebig) — jedes Element außerhalb dieses Laufs, live, damit du es gestalten oder wiederverwenden kannst.

## Wofür Bereich behalten gedacht ist

Bereich behalten nimmt eine **Scheibe** einer Liste nach Position — Elemente Anfang bis Anfang + Anzahl. Anfang kann vom Ende aus zählen (−1 ist das letzte Element), und eine **Anzahl von 0 (oder weniger) bedeutet „bis zum Ende"**, sodass `Anfang 3, Anzahl 0` alles ab Element 3 behält. Beide Ausgänge bleiben live, sodass die Elemente, die du fallen lässt, nicht verloren gehen — gestalte sie anders oder leite sie woandershin.

Es ist das Mitglied der Behalten-Familie für zusammenhängende Läufe: [Jedes N-te behalten](node-filter-by-index) dünnt nach einem Schritt aus, [Nach Muster behalten](node-keep-by-pattern) wählt nach einer Maske aus, und Bereich behalten nimmt einen soliden Block.

## Siehe auch

- [Jedes N-te behalten](node-filter-by-index) — jedes N-te Element statt eines Blocks behalten
- [Nach Muster behalten](node-keep-by-pattern) — Elemente nach einer Textmaske oder Indexliste behalten
- [Element bei Index](node-item-at-index) — ein einzelnes Element statt eines Laufs herausziehen
- [Listen & Sammlungen](lists-collections) — wie eine Liste über eine Leitung reist
