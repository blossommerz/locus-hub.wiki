<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Segment zerlegen

‹ Zurück: [Daten](nodes-data) | Weiter: [Linie zerlegen](node-explode-line) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1>Segment zerlegen (Knoten)</h1>
<!-- icon pending: ../images/icons/node-explode-segment.png — Blossom to design + upload -->

*Die zwei Endpunkte eines Segments (Anfang, Ende).*

<p align="center"><a href="../images/de/diagrams/node-explode-segment-effect.png"><img src="../images/de/diagrams/node-explode-segment-effect.png" width="460" alt="Ein neutrales Segment mit seinen zwei Endpunkten als Akzentpunkte extrahiert, Anfang und Ende."></a></p>

<p align="center"><a href="../images/de/diagrams/node-explode-segment.png"><img src="../images/de/diagrams/node-explode-segment.png" width="334" alt="Segment zerlegen – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Segment zerlegen

> [!NOTE]
> **Der Eingang ist ein Platzhalter.** Sein Sockel ist vom Typ `beliebig` (grau), nicht Segment/Kurve (grün). Jeder Zerlegen-Knoten nimmt `beliebige` Geometrie und zieht die Teile heraus, die sein Name andeutet — eine Folge davon, dass die Ausgangssockel eines Knotens bei seiner Definition festgelegt sind. So kannst du gemischte Geometrie einspeisen und bekommst nur die Endpunkte der Segmente zurück. *(Ob Segment zerlegen stattdessen Eingaben, die keine Segmente sind, ablehnen sollte, wird derzeit geprüft — [#162](https://github.com/blossommerz/locus-hub/issues/162).)*

## Eingänge

- **Segment** (beliebig) — das zu zerlegende Segment.

## Ausgänge

- **Anfang** (Punkt) — der erste Endpunkt des Segments.
- **Ende** (Punkt) — der andere Endpunkt des Segments.
