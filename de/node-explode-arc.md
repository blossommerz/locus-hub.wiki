<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Bogen zerlegen

‹ Zurück: [Strahl zerlegen](node-explode-ray) | Weiter: [Kreis zerlegen](node-explode-circle) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1>Bogen zerlegen (Knoten)</h1>
<!-- icon pending: ../images/icons/node-explode-arc.png — Blossom to design + upload -->

*Das Zentrum, die Endpunkte und der Radius eines Bogens.*

<p align="center"><a href="../images/de/diagrams/node-explode-arc-effect.png"><img src="../images/de/diagrams/node-explode-arc-effect.png" width="440" alt="Ein Bogen mit seinem Zentrum, Anfang und Ende als Akzentpunkte extrahiert und einer gestrichelten Radius-Speiche."></a></p>

<p align="center"><a href="../images/de/diagrams/node-explode-arc.png"><img src="../images/de/diagrams/node-explode-arc.png" width="334" alt="Bogen zerlegen – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Bogen zerlegen

> [!NOTE]
> Der Eingangssockel ist vom Typ `beliebig` (grauer Platzhalter), nicht bogenspezifisch — siehe [Segment zerlegen](node-explode-segment) dafür, warum die gesamte Zerlegen-Familie so funktioniert.


## Eingänge

- **Bogen** (beliebig) — der in seine Teile zu zerlegende Bogen.

## Ausgänge

- **Zentrum** (Punkt) — der Zentrumspunkt des Bogens.
- **Anfang** (Punkt) — der Punkt, an dem der Bogen beginnt.
- **Ende** (Punkt) — der Punkt, an dem der Bogen endet.
- **Radius** (Zahl) — der Radius des Bogens, in **mm**.
