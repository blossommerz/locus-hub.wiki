<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › DrehenVariante

‹ Vorherige: [PlatzierenVariante](node-placevariant) | Nächste: [SpiegelnVariante](node-mirrorvariant) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotatevariant.png" width="60" alt="DrehenVariante-Knotensymbol">&nbsp;&nbsp;&nbsp;DrehenVariante (Knoten)</h1>

*Das rotatorische Gegenstück zu PlatzierenVariante: an jedem Ort stempelt es eine rotatorische Rosette, deren jede Kopie ein unabhängiges Mitglied einer Sammlung ist, um Basis gedreht.*

<p align="center"><a href="../images/de/diagrams/node-rotatevariant.png"><img src="../images/de/diagrams/node-rotatevariant.png" width="334" alt="DrehenVariante-Knotendiagramm"></a></p>

Verdrahte ein Zufall-Pro-Punkt-Feld in Index, und jedes Blütenblatt an jedem Ort ist eine frische Ziehung (z. B. ein p6-Blatt, bei dem jede Kachel zufällig ist). Winkel/Wiederholen/Original behalten formen die Rosette

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ DrehenVariante


## Eingänge

- **Sammlung** (beliebig) — die Menge der Mitglieder, aus der ausgewählt wird.
- **Punkte** (Punkt) — die Orte; auf jedem wird eine Rosette gestempelt.
- **Basispunkt** (Punkt) — die Stelle, um die sich jedes Mitglied dreht und auf die es landet; Standard ist sein Schwerpunkt.
- **Winkel°** (beliebig) — Grad pro Rotationsslot; Kopie k sitzt bei k × Winkel° (positive Werte drehen im Uhrzeigersinn).
- **Wiederholen** (Zahl) — wie viele gedrehte Kopien pro Rosette.
- **Original behalten** (ein/aus) — auch die ungedrehte Wahl bei Slot 0 einschließen.
- **Index** (beliebig) — welches Mitglied jeder Slot zieht (0-basiert, umlaufend); eine Zahl, ein Pro-Kopie-Feld oder eine **Liste** (ein Index pro Kopie).

## Ausgänge

- **Geometrie** (beliebig) — die Kopien der Rosette als Liste, jede ihre eigene Gruppe.

## Der Index-Eingang — ein Mitglied oder eine Ziehung pro Kopie

**Index** (typisiert als *beliebig*) wählt, welches Mitglied der **Sammlung** bei jeder Rosettenkopie verwendet wird:

- **Eine Zahl** — jede Kopie verwendet dasselbe Mitglied (0-basiert, umlaufend).
- **Ein Zufall-„Pro-Punkt"-Feld** — jede Kopie zieht ihr eigenes Mitglied unabhängig, eine frische Variante pro Ort.

## Verwandt

- [Drehen](node-rotate) — die Version für eine einzelne Form · [PlatzierenVariante](node-placevariant) · [SpiegelnVariante](node-mirrorvariant) · [DrehenSpiegelnVariante](node-rotatemirrorvariant) — dieselbe Idee platziert, gespiegelt oder beides.
- [Sammeln](node-collect) — die Sammlung aufbauen · [Zufall](node-random) — ein anderes Mitglied pro Kopie über **Index** · [Listen & Sammlungen](lists-collections)
