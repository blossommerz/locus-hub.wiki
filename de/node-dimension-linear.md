<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Maß: Linear

‹ Zurück: [Markierung](node-tick) | Weiter: [Maß: Winkel](node-dimension-angle) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-dimension-linear.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-dimension-linear.png" width="60" alt="Maß: Linear – Knotensymbol">&nbsp;&nbsp;&nbsp;Maß: Linear (Knoten)</h1>

*Ein lineares Maß zwischen zwei Punkten — baue eine Maßanmerkung direkt im Graphen.*

<p align="center"><img src="../images/de/diagrams/node-dimension-linear.png" width="334" alt="Maß: Linear – Knotendiagramm"></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Maß: Linear

## Eingänge

- **Punkt 1** (Punkt) / **Punkt 2** (Punkt) — die zu messende Spanne.
- **Distanz** (beliebig, editierbar) — wie weit die Maßlinie von der Spanne absteht. Verdrahte einen **Punkt**, und die Linie verläuft durch ihn (der Distanz-Sockel, wie die Breite des [Gerichteten Rechtecks](node-rectangle-directed)), oder gib eine **Zahl** oder ein Wert-**Feld** an.
- **Typ** — ein Aufklappmenü: **Ausgerichtet** (Distanz entlang a→b), **Horizontal** (|Δx|) oder **Vertikal** (|Δy|). Eine verdrahtete Ganzzahl überschreibt es per Index (0/1/2).

## Ausgänge

- **Maß** (beliebig) — eine **Maß**-Nutzlast, durch [Realisieren](node-realize) in ein echtes Modellmaß materialisiert. Die Ausgabe ist eine **Liste** (jeder Eintrag indiziert seine eigenen Punkte), daher verdrahte sie durch [Sammeln](node-collect), um mehrere Maße auf einmal zu sammeln.

## Siehe auch

- **In der Modellansicht:** [Maß: Linear](draw-dimension) — dasselbe Maß von Hand zeichnen.
- [Pfeilstil](node-arrow-style) — die Pfeilspitzen festlegen, bevor du realisierst.
- [Maße](dimensions) — was Maße messen, wie sie gestaltet werden und wie sie exportiert werden.
- Ein knotenerzeugtes Maß verhält sich und **exportiert** genau wie ein von Hand gezeichnetes, auf derselben Anmerkungs-Ebene.
