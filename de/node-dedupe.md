<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Duplikate entfernen

‹ Zurück: [Sortieren](node-sort) | Weiter: [Scheitel verschweißen](node-weld-vertices) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-dedupe.png" width="60" alt="Duplikate entfernen – Knotensymbol">&nbsp;&nbsp;&nbsp;Duplikate entfernen (Knoten)</h1>

*Entfernt funktional identische doppelte Formen (gleiche Form, gleicher Ort, innerhalb einer Toleranz) und behält die erste; z. B.*

<p align="center"><a href="../images/de/diagrams/node-dedupe-effect.png"><img src="../images/de/diagrams/node-dedupe-effect.png" width="440" alt="Eine L-Form mit einem geisterhaften Duplikat obendrauf, das entfernt wird, plus eine eigenständige behaltene Form — identische Kopien werden verworfen, die erste bleibt erhalten."></a></p>

<p align="center"><a href="../images/de/diagrams/node-dedupe.png"><img src="../images/de/diagrams/node-dedupe.png" width="334" alt="Duplikate entfernen – Knotendiagramm"></a></p>

die zusammenfallenden Kopien, die ein Drehen an der Symmetrie eines Musters hinterlässt

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Duplikate entfernen


## Eingänge

- **Geometrie** (beliebig) — der Strom, aus dem doppelte Formen entfernt werden.
- **Toleranz** (Zahl) — wie nah zwei Formen als identisch gelten.

## Ausgänge

- **Geometrie** (beliebig) — die Geometrie mit entfernten Duplikaten.
