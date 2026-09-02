<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Kreis zerlegen

‹ Zurück: [Bogen zerlegen](node-explode-arc) | Weiter: [Rechteck / Polygon zerlegen](node-explode-polygon) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1>Kreis zerlegen (Knoten)</h1>
<!-- icon pending: ../images/icons/node-explode-circle.png — Blossom to design + upload -->

*Das Zentrum und der Radius eines Kreises.*

<p align="center"><a href="../images/de/diagrams/node-explode-circle-effect.png"><img src="../images/de/diagrams/node-explode-circle-effect.png" width="380" alt="Ein Kreis mit seinem Zentrum als Akzentpunkt extrahiert und einer gestrichelten Radius-Speiche."></a></p>

<p align="center"><a href="../images/de/diagrams/node-explode-circle.png"><img src="../images/de/diagrams/node-explode-circle.png" width="334" alt="Kreis zerlegen – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Kreis zerlegen

> [!NOTE]
> Der Eingangssockel ist vom Typ `beliebig` (grauer Platzhalter), nicht kreisspezifisch — siehe [Segment zerlegen](node-explode-segment) dafür, warum die gesamte Zerlegen-Familie so funktioniert.


## Eingänge

- **Kreis** (beliebig) — der zu zerlegende Kreis.

## Ausgänge

- **Zentrum** (Punkt) — der Zentrumspunkt des Kreises.
- **Radius** (Zahl) — der Radius des Kreises, in **mm**.
