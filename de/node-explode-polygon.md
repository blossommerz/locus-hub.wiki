<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Rechteck / Polygon zerlegen

‹ Zurück: [Kreis zerlegen](node-explode-circle) | Weiter: [Scheitel](node-vertices) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1>Rechteck / Polygon zerlegen (Knoten)</h1>
<!-- icon pending: ../images/icons/node-explode-polygon.png — Blossom to design + upload -->

*Die Eckpunkte und Kantensegmente einer geschlossenen Form.*

<p align="center"><a href="../images/de/diagrams/node-explode-polygon-effect.png"><img src="../images/de/diagrams/node-explode-polygon-effect.png" width="460" alt="Ein Rechteck, zerlegt in seine Eckpunkte und seine Kantensegmente, beide akzentfarben."></a></p>

<p align="center"><a href="../images/de/diagrams/node-explode-polygon.png"><img src="../images/de/diagrams/node-explode-polygon.png" width="334" alt="Rechteck / Polygon zerlegen – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Rechteck / Polygon zerlegen


Zerlegt ein Rechteck, Quadrat oder eine andere geradkantige geschlossene Form in ihre Teile: jede Ecke als Punkt und jede Kante als eigenes Segment.

> [!NOTE]
> Der Eingangssockel ist vom Typ `beliebig` (grauer Platzhalter), nicht formspezifisch — siehe [Segment zerlegen](node-explode-segment) dafür, warum die gesamte Zerlegen-Familie so funktioniert.

## Eingänge

- **Form** (beliebig) — die zu zerlegende geschlossene Form.

## Ausgänge

- **Ecken** (Punkt) — die Eckpunkte der Form.
- **Kanten** (Kurve) — jede Seite als eigenes Segment.
