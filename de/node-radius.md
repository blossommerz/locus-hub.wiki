<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Radius

‹ Vorherige: [Winkel](node-angle) | Nächste: [Fläche](node-area) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-radius.png" width="60" alt="Radius-Knotensymbol">&nbsp;&nbsp;&nbsp;Radius (Knoten)</h1>

*Der Radius eines Kreises oder Bogens (exakt), oder die Länge eines Segments, als Zahl herausgezogen.*

<p align="center"><a href="../images/de/diagrams/node-radius-effect.png"><img src="../images/de/diagrams/node-radius-effect.png" width="340" alt="Ein Kreis mit einer Akzent-Radiusspeiche und seinem als 14,0 mm ausgelesenen Radius."></a></p>

<p align="center"><a href="../images/de/diagrams/node-radius.png"><img src="../images/de/diagrams/node-radius.png" width="334" alt="Radius-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Radius


## Eingänge

- **Geometrie** (beliebig) — der zu messende Kreis, Bogen, das Segment oder die Punkte.

## Ausgänge

- **Radius** (Zahl) — der Radius (oder die Segmentlänge) als Zahl, in **mm**.

## Was Radius liest

**Radius** zieht eine Länge aus jeder Geometrie, die du hineingibst, nach derselben Regel wie der Radius-Eingang eines Kreises:

- **Ein Kreis oder Bogen** — sein exakter Radius.
- **Ein Segment, oder zwei Punkte** — der Abstand zwischen den Enden.
- **Drei oder mehr Punkte** — ihr durchschnittlicher Abstand vom Schwerpunkt.
