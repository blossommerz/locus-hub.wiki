<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Jedes N-te behalten

‹ Zurück: [Nach Fläche behalten](node-filter-by-area) | Weiter: [Bereich behalten](node-keep-range) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-filter-by-index.png" width="60" alt="Jedes N-te behalten – Knotensymbol">&nbsp;&nbsp;&nbsp;Jedes N-te behalten (Knoten)</h1>
<!-- Renamed "Filter by Index" → "Keep Every Nth" (v0.1.33x). Page slug/filename kept as node-filter-by-index to preserve inbound links; type id is still filterByIndex. Icon (Vera, 2026-08-25) reuses the filterByIndex glyph. -->

*Behält jedes N-te Element und lehnt den Rest ab — Jedes legt den Schritt fest, Versatz die Phase. Beide Ausgänge sind live.*

<p align="center"><a href="../images/de/diagrams/node-filter-by-index-effect.png"><img src="../images/de/diagrams/node-filter-by-index-effect.png" width="460" alt="Eine Liste von acht Elementen, indiziert 0 bis 7. Mit Jedes 2 und Versatz 0 enthält der Ausgang Behalten die Elemente 0, 2, 4, 6 (akzentfarben dargestellt) und der Ausgang Abgelehnt die Elemente 1, 3, 5, 7 (geistert dargestellt) — die beiden Ausgänge teilen die Liste nach Position auf, keiner geht verloren."></a></p>

<p align="center"><a href="../images/de/diagrams/node-filter-by-index-grid-effect.png"><img src="../images/de/diagrams/node-filter-by-index-grid-effect.png" width="520" alt="Zwei nebeneinanderliegende 6×6-Raster mit 36 Elementen, indiziert 0 bis 35 in Lesereihenfolge. Mit Jedes 4 hebt das linke Raster die Behalten-Elemente (0, 4, 8, 12, …, 32) akzentfarben hervor; das rechte Raster hebt ihr genaues Komplement, die Abgelehnt-Elemente, neutral hervor. Ausgegraute Zellen in jedem Raster zeigen, was dieser Ausgang verwirft."></a></p>

<p align="center"><a href="../images/de/diagrams/node-filter-by-index.png"><img src="../images/de/diagrams/node-filter-by-index.png" width="334" alt="Jedes N-te behalten – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Jedes N-te behalten


Leitet jedes Element nach seiner Position in der Liste an **Behalten** oder **Abgelehnt** weiter. **Jedes** legt den Schritt fest — Jedes 2 behält jedes zweite Element, Jedes 3 behält eines von drei. **Versatz** verschiebt die Phase, sodass das Muster bei einem anderen Element beginnen kann; er läuft um, sodass ein negativer Versatz trotzdem im Bereich landet. Da **Abgelehnt** ebenfalls ein Live-Ausgang ist, kannst du die verworfenen Elemente anders gestalten, statt sie zu verlieren.

Jedes und Versatz sind direkt auf der Knotenfläche editierbar — doppelklicken und tippen, keine Verdrahtung nötig.

## Eingänge

- **Geometrie** (beliebig) — die nach Position zu filternde Liste von Elementen.
- **Jedes** (Zahl, editierbar — Vorgabe 2)
- **Versatz** (Zahl, editierbar — Vorgabe 0)

## Ausgänge

- **Behalten** (beliebig) — die Elemente an jeder N-ten Position
- **Abgelehnt** (beliebig) — die dazwischenliegenden Elemente
