<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Nach Fläche behalten

‹ Zurück: [Nach Typ trennen](node-separate-by-type) | Weiter: [Jedes N-te behalten](node-filter-by-index) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1>Nach Fläche behalten (Knoten)</h1>
<!-- icon pending: ../images/icons/node-filter-by-area.png — Blossom to design + upload -->

*Geschlossene Regionen nach Fläche behalten oder ablehnen. Punkte und offene Kurven laufen immer zu Behalten durch.*

<p align="center"><a href="../images/de/diagrams/node-filter-by-area-effect.png"><img src="../images/de/diagrams/node-filter-by-area-effect.png" width="500" alt="Vier Regionen unterschiedlicher Größe; die beiden mittelgroßen werden akzentfarben behalten, die zu kleine und die zu große sind ausgegraut."></a></p>

<p align="center"><a href="../images/de/diagrams/node-filter-by-area.png"><img src="../images/de/diagrams/node-filter-by-area.png" width="334" alt="Nach Fläche behalten – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Nach Fläche behalten


Leitet jede geschlossene Region nach ihrer Fläche an **Behalten** oder **Abgelehnt** weiter. Setze ein **Min**, um Splitter zu verwerfen, ein **Max**, um die großen Stücke zu verwerfen, oder beides, um ein Band zu behalten. **Max. Fläche 0** bedeutet keine obere Grenze. Lose Punkte und offene Kurven sind keine Flächen, daher fallen sie immer zu Behalten durch.

Min und Max sind direkt auf der Knotenfläche editierbar — doppelklicken und tippen, keine Verdrahtung nötig.

## Eingänge

- **Geometrie** (beliebig) — die nach Regionsfläche zu filternde Geometrie.
- **Min. Fläche** (Zahl, editierbar — Vorgabe 0) — die kleinste zu behaltende Fläche, in **mm²**.
- **Max. Fläche** (Zahl, editierbar — Vorgabe 0; 0 = keine obere Grenze) — die größte zu behaltende Fläche, in **mm²**.

## Ausgänge

- **Behalten** (beliebig) — Regionen im Bereich, plus alle Punkte und offenen Kurven
- **Abgelehnt** (Region) — Regionen außerhalb des Bereichs
