<!-- breadcrumb -->
[Home](Home) › [Transformieren](nodes-transform) › Muster: Gerichtet

‹ Vorheriges Thema: [Muster](node-array) | Nächstes Thema: [Platzieren](node-place) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-array-directed.png" width="60" alt="Muster: Gerichtet-Knoten-Icon">&nbsp;&nbsp;&nbsp;Muster: Gerichtet (Knoten)</h1>

*Gitteranordnung entlang zweier Basisvektoren; Vektor 1/2 als Segment (a→b) oder Punktspitze + Basispunkt (Spitze − Basis); für gescherte/schiefe/hexagonale Gitter; Entzerren (0/1/2) verhindert das Kippen.*

<p align="center"><a href="../images/de/diagrams/node-array-directed-effect.png"><img src="../images/de/diagrams/node-array-directed-effect.png" width="540" alt="Muster: Gerichtet-Effekt: eine L-Form, gekachelt entlang zweier Richtungsvektoren (Vektor 1 und Vektor 2) zu einem gescherten Raster."></a></p>

<p align="center"><a href="../images/de/diagrams/node-array-directed.png"><img src="../images/de/diagrams/node-array-directed.png" width="334" alt="Muster: Gerichtet-Knotendiagramm"></a></p>

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Muster: Gerichtet


## Eingänge

- **Geometrie** (beliebig) — die über das Gitter zu kachelnde Form.
- **Anzahl X** (Zahl) — Anzahl der Schritte entlang Vektor 1.
- **Anzahl Y** (Zahl) — Anzahl der Schritte entlang Vektor 2.
- **Entzerren** (Aufklappmenü) — hält den Block rechteckig trotz gescherter Vektoren: **0** aus, **1** begradigt Vektor 1 über die Spalten, **2** begradigt Vektor 2 über die Zeilen. Wird als Aufklappmenü angezeigt, wenn unverdrahtet.
- **Vektor 1** (beliebig) — der erste Basisschritt; ein Segment (a→b), oder eine Punktspitze gepaart mit Basis.
- **Vektor 2** (beliebig) — der zweite Basisschritt; ein Segment (a→b), oder eine Punktspitze gepaart mit Basis.
- **Basis** (Punkt) — der Punkt, von dem ein als Spitze angegebener Vektor gemessen wird (Spitze − Basis).
- **Zentrieren** (an/aus) — aus (Standard) lässt das Gitter in eine Richtung von Basis aus wachsen; an zentriert es auf Basis.
- **Verschweißen** (an/aus) — berührende Kopien zu verschmolzenen Regionen verschmelzen.
- **Verschweiß-Toleranz** (Zahl) — die Abstandstoleranz für das Verschweißen.

## Ausgänge

- **Geometrie** (beliebig) — das Gitter der Kopien als Liste, jede Zelle ihre eigene Gruppe.

## Vektor 1 & Vektor 2 — ein Segment, oder ein Punkt + Basis

Jeder Basisvektor ist vom Typ *beliebig* und kann auf zwei geometrienative Arten angegeben werden:

- **Ein Segment** — seine a→b-Verschiebung ist der Vektor (Richtung und Länge eingebaut).
- **Ein Punkt, gepaart mit dem Basis-Punkt des Knotens** — der Vektor ist *Spitze − Basis*. Ein Punkt allein ist ein *Ort*, kein Vektor, daher erzeugt er ohne einen Basis-Punkt nichts (es gibt keine Vermutung vom Ursprung aus).
