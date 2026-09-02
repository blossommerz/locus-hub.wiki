<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Tangente

‹ Vorherige: [Winkelhalbierende](node-angle-bisector) | Nächste: [Mittelpunkt](node-midpoint) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-tangent.png" width="60" alt="Tangente-Knotensymbol">&nbsp;&nbsp;&nbsp;Tangente (Knoten)</h1>

*Die Tangentiallinie von einem Punkt an einen Kreis; der Seite-Schalter wählt, welche der beiden.*

<p align="center"><a href="../images/de/diagrams/node-tangent-effect.png"><img src="../images/de/diagrams/node-tangent-effect.png" width="480" alt="Ein Kreis und ein externer Von-Punkt; der Knoten zeichnet die Tangentiallinie, die den Kreis berührt, mit einer Rechtwinkelmarkierung dort, wo der Radius auf sie trifft. Die Tangente der anderen Seite wird als Geist gezeigt."></a></p>

<p align="center"><a href="../images/de/diagrams/node-tangent.png"><img src="../images/de/diagrams/node-tangent.png" width="334" alt="Tangente-Knotendiagramm"></a></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Tangente


## Eingänge

- **Von** (Punkt) — der externe Punkt, von dem die Tangente ausgeht.
- **Kreis** (Region) — der Kreis oder Bogen, den die Linie berührt.
- **Seite** (ein/aus) — wählt, welche der beiden Tangenten; siehe unten.

## Ausgänge

- **Tangente** (Kurve) — die Tangentiallinie vom Punkt zum Kreis.

## Der Kreis-Eingang

**Kreis** liest den ersten **Kreis oder Bogen**, den es in der verdrahteten Geometrie findet — ein voller Kreis oder jeder Bogen trägt sein Zentrum und seinen Radius bei. Ein **Von**-Punkt, der innerhalb oder auf diesem Kreis liegt, hat keine Tangente und wird übersprungen.

## Der Seite-Schalter

Von jedem externen Punkt gibt es **zwei** Tangentiallinien zu einem Kreis — eine berührt jede Seite. Der Knoten zeichnet nur eine davon, und **Seite** wählt welche:

- **aus** (Standard) — die Tangente auf der Gegen-Uhrzeigersinn-Seite (der +φ-Berührpunkt).
- **an** — die andere (die −φ-Seite).

Kippe den Schalter, um zur anderen Tangente zu wechseln; verdrahte einen [Schalter](node-toggle)-Knoten in **Seite**, um die Wahl von anderswo im Graphen zu steuern oder beide durchzufahren. (Im Modellier-[Tangente](construct-tangent)-Werkzeug wählst du die Seite stattdessen, indem du den Tangentenpunkt ziehst — dieser Schalter ist der Stellvertreter des Knotens dafür.)

## Verwandt

- **Im Modellierfenster:** [Tangente](construct-tangent) — konstruiere dieselbe Tangente direkt auf der Zeichenfläche.
