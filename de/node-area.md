<!-- breadcrumb -->
[Home](Home) › [Daten](nodes-data) › Fläche

‹ Vorheriges Thema: [Radius](node-radius) | Nächstes Thema: [Reihe](node-series) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- diagrams DONE 2026-08-20: node-area-effect.png (build_node_effects.mjs 'area') + node-area.png card (build_batch.py; spec added to diagram_specs.json). Still pending: ../images/icons/node-area.png (icon — Blossom to draw). -->
<h1><img src="../images/icons/node-area.png" width="60" alt="Fläche-Knoten-Icon">&nbsp;&nbsp;&nbsp;Fläche (Knoten)</h1>

*Die gesamte umschlossene Fläche der Eingangsregionen — Löcher subtrahiert, Bögen exakt. Das Flächen-Gegenstück zu [Länge](node-length).*

<p align="center"><a href="../images/de/diagrams/node-area-effect.png"><img src="../images/de/diagrams/node-area-effect.png" width="440" alt="Eine Region mit einer Aussparung, ihre umschlossene Fläche ausgelesen als Akzentwert in Quadratmillimetern."></a></p>

<p align="center"><a href="../images/de/diagrams/node-area.png"><img src="../images/de/diagrams/node-area.png" width="334" alt="Fläche-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Fläche


## Eingänge

- **Geometrie** (beliebig) — die zu messende Regionsgeometrie.

## Ausgänge

- **Fläche** (Zahl) — die gesamte umschlossene Fläche der Eingangsregionen, in **Quadratmillimetern (mm²)**. (Knotengeometrie ist immer in Millimetern, daher kommt eine Fläche in mm² heraus.)

## Was Fläche misst

**Fläche** summiert die umschlossene Fläche jeder **geschlossenen** Kontur in der Geometrie, mit exakter Behandlung von Kurven:

- **Löcher subtrahieren.** Eine Region mit Aussparungen meldet ihre wahre Materialfläche — innere Schleifen winden sich in die entgegengesetzte Richtung und werden von der Summe abgezogen.
- **Bögen sind exakt.** Bogenumrandete Regionen nutzen die echte Bogenfläche, keine Polygon-Näherung.
- **Offene Konturen und lose Punkte tragen nichts bei** — nur geschlossene Regionen haben eine Fläche.
