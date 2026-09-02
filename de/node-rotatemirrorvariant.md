<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › DrehenSpiegelnVariante

‹ Vorherige: [SpiegelnVariante](node-mirrorvariant) | Nächste: [Polarverzerrung](node-polar-warp) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotatemirrorvariant.png" width="60" alt="DrehenSpiegelnVariante-Knotensymbol">&nbsp;&nbsp;&nbsp;DrehenSpiegelnVariante (Knoten)</h1>

*Das Dieder-Gegenstück: an jedem Ort eine gespiegelte rotatorische Rosette (Kaleidoskop), deren jede Kopie ein unabhängiges Mitglied einer Sammlung ist — jeder Rotationsslot erhält die Kachel UND ihre Reflexion.*

<p align="center"><a href="../images/de/diagrams/node-rotatemirrorvariant.png"><img src="../images/de/diagrams/node-rotatemirrorvariant.png" width="334" alt="DrehenSpiegelnVariante-Knotendiagramm"></a></p>

Verdrahte ein Zufall-Pro-Punkt-Feld in Index für eine frische Ziehung pro Kopie. Wiederholen 1/2/3/5 ergibt die Gruppen D2/D3/D4/D6 (pmm…cmm / p3m / p4m / p6m)

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ DrehenSpiegelnVariante


## Eingänge

- **Sammlung** (beliebig) — die Menge der Mitglieder, aus der ausgewählt wird.
- **Punkte** (Punkt) — die Orte; auf jedem wird eine gespiegelte Rosette gestempelt.
- **Basispunkt** (Punkt) — die Stelle, um die sich jedes Mitglied spiegelt, dreht und auf die es landet; Standard ist sein Schwerpunkt.
- **Winkel°** (beliebig) — Grad pro Rotationsslot; Kopie k sitzt bei k × Winkel° (positive Werte drehen im Uhrzeigersinn).
- **Wiederholen** (Zahl) — Rotationsslots pro Rosette; 1/2/3/5 ergibt D2/D3/D4/D6.
- **Original behalten** (ein/aus) — auch den ungedrehten Slot bei 0 einschließen.
- **Achse A** (Punkt) — erster Punkt, der die Spiegelachse festlegt; halte ihn an der Basis.
- **Achse B** (Punkt) — zweiter Punkt, der die Spiegelachse festlegt.
- **Index** (beliebig) — welches Mitglied jede Kopie zieht (0-basiert, umlaufend); eine Zahl, ein Pro-Kopie-Feld oder eine **Liste** (ein Index pro Kopie).

## Ausgänge

- **Geometrie** (beliebig) — die Kopien der gespiegelten Rosette als Liste, jede ihre eigene Gruppe.

## Der Index-Eingang — ein Mitglied oder eine Ziehung pro Kopie

**Index** (typisiert als *beliebig*) wählt, welches Mitglied der **Sammlung** bei jeder Kopie der kaleidoskopischen Rosette verwendet wird:

- **Eine Zahl** — jede Kopie verwendet dasselbe Mitglied (0-basiert, umlaufend).
- **Ein Zufall-„Pro-Punkt"-Feld** — jede Kopie zieht ihr eigenes Mitglied unabhängig.

## Verwandt

- [PlatzierenVariante](node-placevariant) · [DrehenVariante](node-rotatevariant) · [SpiegelnVariante](node-mirrorvariant) — die einfacheren Varianten; diese hier kombiniert Rotation und Reflexion zu einer Dieder-Rosette.
- [Sammeln](node-collect) — die Sammlung aufbauen · [Zufall](node-random) — ein anderes Mitglied pro Kopie über **Index** · [Listen & Sammlungen](lists-collections)
