<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Rechteck: Gerichtet

‹ Vorherige: [Rechteck: XY-ausgerichtet](node-rectangle-xy-aligned) | Nächste: [Quadrat](node-square) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rectangle-directed.png" width="60" alt="Rechteck: Gerichtet-Knotensymbol">&nbsp;&nbsp;&nbsp;Rechteck: Gerichtet (Knoten)</h1>

*Ein Rechteck aus einer Kante und einer senkrechten Breite — in jedem Winkel.*

<p align="center"><a href="../images/de/diagrams/node-rectangle-directed.png"><img src="../images/de/diagrams/node-rectangle-directed.png" width="334" alt="Rechteck: Gerichtet-Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Rechteck: Gerichtet

**Ecke 1** und **Ecke 2** legen eine Kante fest — die Grundlinie —, und das Rechteck wird senkrecht dazu aufgebaut, sodass ein Kippen dieser Kante das ganze Rechteck kippt. Wie weit die gegenüberliegende Kante von der Grundlinie entfernt liegt, ist die **Breite**. Es paart die Eckenlisten index-für-index, ein Rechteck pro Paar. Für ein aufrechtes Rechteck, das nie kippt, verwende [Rechteck: XY-ausgerichtet](node-rectangle-xy-aligned).

## Die Breite festlegen

Der einzelne **Breite**-Eingang legt die ferne Kante fest, und *wie*, hängt davon ab, was du hineinverdrahtest — einen Punkt, eine Zahl oder ein Wert-Feld.

### Durch einen Punkt

<p align="center"><a href="../images/de/diagrams/node-rectangle-directed-through.png"><img src="../images/de/diagrams/node-rectangle-directed-through.png" width="380" alt="Breite aus einem in den Breite-Eingang verdrahteten Punkt"></a></p>

Verdrahte einen **Punkt** in **Breite**, und die ferne Kante wird so platziert, dass sie durch ihn verläuft — die Breite wird zum senkrechten Abstand von der Grundlinie zu diesem Punkt. Greife hierzu, wenn das Rechteck eine bestimmte Stelle erreichen muss. Ein verdrahteter Punkt hat Vorrang; eine Zahl oder ein Feld wird sonst gelesen.

### Eine Zahl

<p align="center"><a href="../images/de/diagrams/node-rectangle-directed-width-number.png"><img src="../images/de/diagrams/node-rectangle-directed-width-number.png" width="380" alt="Breite aus einer Zahl"></a></p>

Verdrahte eine Zahl in **Breite** — eingetippt, oder von einem [Schieberegler](node-slider) oder einer [Zahl](node-number). Jedes Rechteck erhält diese feste senkrechte Breite; ein negativer Wert baut es auf der anderen Seite der Grundlinie.

### Ein Wert-Feld

<p align="center"><a href="../images/de/diagrams/node-rectangle-directed-width-field.png"><img src="../images/de/diagrams/node-rectangle-directed-width-field.png" width="380" alt="Breite aus einem Wert-Feld"></a></p>

Verdrahte ein Wert-Feld in **Breite** (zum Beispiel [Bildabtastung](node-image-sample) → [Kurven-Mapper](node-graph-mapper)). Die Breite jedes Rechtecks wird am Mittelpunkt seiner Grundlinie aus dem Feld abgetastet, sodass eine Reihe von Grundlinien zu Balken wird, deren Höhen das Bild wiedergeben.

## Eingänge

- **Ecke 1** (Punkt) / **Ecke 2** (Punkt) — die Grundlinienkante.
- **Breite** (beliebig) — legt die ferne Kante auf vier Arten fest: einen **Punkt** (die Kante verläuft durch ihn), eine **Zahl** (in **mm**), ein **Wert-Feld**, oder eine **Liste** (eine Breite pro Rechteck). Punkt- und Zahlenlisten werden index-für-index mit den Ecken gepaart.

## Ausgänge

- **Geometrie** (Region) — ein Rechteck pro Eckenpaar.

## Siehe auch

- **In der Modellierungsansicht:** [Rechteck (gerichtet)](draw-rect-directed) — zeichne dasselbe Rechteck direkt auf der Zeichenfläche.
- [Bildabtastung](node-image-sample) · [Kurven-Mapper](node-graph-mapper) — Wert-Feld-Quellen für den **Breite**-Eingang (bildgesteuerte Balken).
- [Feldfähige Knoten](field-nodes) — welche Eingänge ein Feld lesen können · [Die Halbton-Pipeline](pipeline)
