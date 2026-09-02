<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Maß: Radial

‹ Zurück: [Maß: Winkel](node-dimension-angle) | Weiter: [Pfeilstil](node-arrow-style) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-radial.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-radial.png" width="60" alt="Maß: Radial – Knotensymbol">&nbsp;&nbsp;&nbsp;Maß: Radial (Knoten)</h1>

*Ein Radius- (oder Durchmesser-) Maß aus einem Zentrumspunkt und einem Randpunkt.*

<p align="center"><img src="../images/de/diagrams/node-dimension-radial.png" width="334" alt="Maß: Radial – Knotendiagramm"></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Maß: Radial

## Eingänge

- **Zentrum** (Punkt) — das Zentrum des Kreises.
- **Rand** (Punkt) — ein Punkt auf dem Kreis; der Radius ist `|Rand − Zentrum|`, und die Hinweislinie zeigt darauf. Kein Zielkreis nötig — die beiden Punkte definieren ihn.
- **Distanz** (beliebig, editierbar) — der Abstand der Beschriftung vom Zentrum, der die Platzierung **innen** (< Radius) oder **außen** wählt. Verdrahte einen **Punkt** (Abstand vom Zentrum), oder gib eine **Zahl** oder ein **Feld** an; die Vorgabe setzt die Beschriftung an den Rand.
- **Durchmesser** (boolesch) — verdrahte einen [Schalter](node-toggle), um den **Durchmesser** (⌀) statt des Radius zu beschriften.

## Ausgänge

- **Maß** (beliebig) — eine **Maß**-Nutzlast, materialisiert durch [Realisieren](node-realize). Eine **Liste**, daher sammelt [Sammeln](node-collect) mehrere.

## Siehe auch

- **In der Modellansicht:** [Maß: Radial](draw-dimension-radial) — dasselbe Maß von Hand zeichnen, mit derselben Innen-/Außen-Platzierung.
- [Pfeilstil](node-arrow-style) — die Pfeilspitze der Hinweislinie festlegen.
- [Maße](dimensions) — Messen, Gestalten und Export.
