<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Elliptischer Bogen

‹ Zurück: [Ellipse](node-ellipse) | Weiter: [Rechteck: XY-ausgerichtet](node-rectangle-xy-aligned) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-elliptical-arc.png" width="60" alt="Elliptischer Bogen – Knotensymbol">&nbsp;&nbsp;&nbsp;Elliptischer Bogen (Knoten)</h1>

*Ein Bogen entlang einer Ellipse.*

<p align="center"><a href="../images/de/diagrams/node-elliptical-arc-effect.png"><img src="../images/de/diagrams/node-elliptical-arc-effect.png" width="420" alt="Ein Bogen einer Ellipse, akzentfarben gezeichnet."></a></p>

<p align="center"><a href="../images/de/diagrams/node-elliptical-arc.png"><img src="../images/de/diagrams/node-elliptical-arc.png" width="334" alt="Elliptischer Bogen – Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Elliptischer Bogen

Das Zentrum, der Hauptachsenpunkt und der Nebenachsenpunkt definieren eine zugrunde liegende Ellipse genau wie bei [Ellipse](node-ellipse); die Punkte **Anfang** und **Ende** markieren dann, wo der Bogen entlang dieser Ellipse beginnt und endet. Das Ergebnis ist eine offene **Kurve**, keine geschlossene Region. Sie paart alle fünf Punktlisten index-für-index, ein Bogen pro Satz.

## Eingänge

- **Zentrum** (Punkt) — das Zentrum der zugrunde liegenden Ellipse.
- **Hauptachse** (Punkt) — ein Punkt auf der langen Achse (Hauptradius + Neigung).
- **Nebenachse** (Punkt) — ein Punkt auf der kurzen Achse (Nebenradius).
- **Anfang** (Punkt) — wo der Bogen entlang der Ellipse beginnt.
- **Ende** (Punkt) — wo der Bogen endet.

## Ausgänge

- **Bogen** (Kurve) — ein offener elliptischer Bogen pro Punktsatz.

## Siehe auch

- **In der Modellansicht:** [Elliptischer Bogen](draw-elliptical-arc) — denselben elliptischen Bogen direkt auf der Leinwand zeichnen.
