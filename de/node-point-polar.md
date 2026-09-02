<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Punkt: Polar

‹ Vorherige: [Punkt](node-point) | Nächste: [Segment](node-segment) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-polar.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-polar.png" width="60" alt="Punkt: Polar-Knotensymbol">&nbsp;&nbsp;&nbsp;Punkt: Polar (Knoten)</h1>

*Ein Punkt aus einem Radius und einem Winkel, um ein Zentrum — der saubere Weg, um auf einem Ring oder einer Spirale zu platzieren.*

<p align="center"><a href="../images/de/diagrams/node-point-polar.png"><img src="../images/de/diagrams/node-point-polar.png" width="334" alt="Punkt: Polar-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Punkt: Polar


## Eingänge

- **Radius** (Zahl) — Abstand vom Zentrum, in **mm** (Standard 50). Listenfähig.
- **Winkel** (Zahl) — in **Grad**, dieselbe Konvention wie der Winkel° von Drehen (Standard 0). Listenfähig.
- **Zentrum** (Punkt) — der Punkt, von dem aus alles gemessen wird (Standard ist der Ursprung).

## Ausgänge

- **Punkt** (Punkt) — der resultierende Punkt. Wenn Radius und/oder Winkel **Listen** sind, ist dies eine **Liste von Punkten**, index-für-index gepaart — sodass eine Liste von Radien und eine Liste von Winkeln auf einmal einen ganzen Ring oder eine Spirale platzieren.

## Wie es den Punkt platziert

**Punkt: Polar** baut seinen Punkt vom Zentrum nach außen auf:

`P = Zentrum + (Radius·cos(Winkel°), Radius·sin(Winkel°))`

Da Radius und Winkel listenfähig sind, speise eine [Reihe](node-series) (über [Rechnen](node-math)) hinein, um in einem Knoten viele Punkte entlang einer Kurve anzuordnen — das Herzstück des [Phyllotaxis](phyllotaxis)-Rezepts.

Vergleiche mit [Punkt](node-point), der literale X/Y nimmt — greife zu Punkt: Polar, wann immer sich die Platzierung natürlich als „wie weit draußen, in welchem Winkel" beschreiben lässt.

## Siehe auch

- [Reihe](node-series) — die Indexfolge, die Radius und Winkel steuert
- [Punkt](node-point) — die X/Y-Version
- [Drehen](node-rotate) — dieselbe Gradkonvention
- [Phyllotaxis](phyllotaxis) — das Vorzeigerezept
