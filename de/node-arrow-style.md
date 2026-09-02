<!-- breadcrumb -->
[Home](Home) › [Konstruieren](nodes-construct) › Pfeilstil

‹ Vorheriges Thema: [Maß: Radial](node-dimension-radial) | Nächstes Thema: [Transformieren](nodes-transform) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-arrow-style.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-arrow-style.png" width="60" alt="Pfeilstil-Knoten-Icon">&nbsp;&nbsp;&nbsp;Pfeilstil (Knoten)</h1>

*Pfeilspitzen an alles setzen, was durchfließt — das Maß-Gegenstück zum [Stil](node-style)-Knoten.*

<p align="center"><img src="../images/de/diagrams/node-arrow-style.png" width="334" alt="Pfeilstil-Knotendiagramm"></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Pfeilstil

## Eingänge

- **Geometrie** (beliebig) — worauf Spitzen gesetzt werden. Ein **Maß** bekommt seine Pfeilspitze gesetzt; **jede offene Kurve** bekommt Spitzen auf ihre Endpunkte **gebacken**. Geschlossene Formen (Regionen, Kreise) und Punkte haben keine Enden und laufen unverändert durch.
- **Spitze** — der Spitzenstil: **Dreieck** (gefüllt), **Offen** (ein schlichtes V), oder **Strich** (ein architektonischer Schrägstrich). Eine verdrahtete Ganzzahl überschreibt per Index.
- **Anfang** (boolesch) / **Ende** (boolesch) — die Spitze an jedem Ende ein- oder ausschalten.
- **Länge** (Zahl, editierbar) / **Breite** (Zahl, editierbar) — die Spitzengröße, in **Millimetern**. Was du einstellst, wird gezeichnet und exportiert.

## Ausgänge

- **Geometrie** (beliebig) — dieselbe Geometrie, durchgeleitet mit gesetzten Spitzen (auf einem Maß) oder gebackenen Spitzen (auf einer offenen Kurve). Es ist ein Inline-Modifikator — er verändert nie die Quellgeometrie selbst.

## Wie es funktioniert

Wie [Stil](node-style) sitzt Pfeilstil **inline** im Kabel. Bei einem Maß stempelt er die Spitze auf das Maß, was das eigene Zeichnen und der Export des Maßes dann respektieren. Bei jeder anderen offenen Kurve backt er die Spitze als echte gefüllte Kontur auf den Endpunkt, ausgerichtet an der Tangente des Endes — sodass exportierte Pfeile die Reise nach Illustrator, DXF und in Laser-Werkzeuge überstehen.

## Siehe auch

- [Stil](node-style) — das Kontur/Füllung-Gegenstück, dem dieser entspricht.
- [Maß: Linear](node-dimension-linear) · [Maß: Winkel](node-dimension-angle) · [Maß: Radial](node-dimension-radial) — die Maße, denen er Spitzen gibt.
- [Maße](dimensions) — Pfeilspitzenstile und originalgetreuer Export.
