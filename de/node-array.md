<!-- breadcrumb -->
[Home](Home) › [Transformieren](nodes-transform) › Muster

‹ Vorheriges Thema: [Fase](node-chamfer) | Nächstes Thema: [Muster: Gerichtet](node-array-directed) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-array.png" width="60" alt="Muster-Knoten-Icon">&nbsp;&nbsp;&nbsp;Muster (Knoten)</h1>

*Geometrie in ein Anzahl-X × Anzahl-Y-Raster mit Abstand X/Y kopieren.*

<p align="center"><a href="../images/de/diagrams/node-array-effect.png"><img src="../images/de/diagrams/node-array-effect.png" width="560" alt="Muster-Effekt: eine L-Form, wiederholt in ein 3×2-Raster, mit den Maßen Abstand X und Abstand Y, die von der unteren linken Ecke des Originals ausgehen."></a></p>

<p align="center"><a href="../images/de/diagrams/node-array.png"><img src="../images/de/diagrams/node-array.png" width="334" alt="Muster-Knotendiagramm"></a></p>

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Muster


## Eingänge

- **Geometrie** (beliebig) — die über das Raster zu kachelnde Form.
- **Anzahl X** (Zahl) — Anzahl der Spalten.
- **Anzahl Y** (Zahl) — Anzahl der Zeilen.
- **Abstand X** (Zahl) — horizontaler Abstand zwischen Zellen, in **mm**.
- **Abstand Y** (Zahl) — vertikaler Abstand zwischen Zellen, in **mm**.
- **Zentrieren** (an/aus) — aus (Standard) lässt das Raster in eine Richtung vom Anker aus wachsen; an zentriert das Raster auf den Anker.
- **Verschweißen** (an/aus) — berührende Kopien zu verschmolzenen Regionen verschmelzen.
- **Verschweiß-Toleranz** (Zahl) — die Abstandstoleranz für das Verschweißen.

## Ausgänge

- **Geometrie** (beliebig) — das Raster der Kopien als Liste, jede Zelle ihre eigene Gruppe.
