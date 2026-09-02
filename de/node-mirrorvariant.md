<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › SpiegelnVariante

‹ Vorherige: [DrehenVariante](node-rotatevariant) | Nächste: [DrehenSpiegelnVariante](node-rotatemirrorvariant) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-mirrorvariant.png" width="60" alt="SpiegelnVariante-Knotensymbol">&nbsp;&nbsp;&nbsp;SpiegelnVariante (Knoten)</h1>

*Das Reflexions-Gegenstück zu PlatzierenVariante: an jedem Ort ein gespiegeltes Paar, dessen Original und Reflexion jeweils ein unabhängiges Mitglied einer Sammlung sind, über eine Achse (Achse A→Achse B).*

<p align="center"><a href="../images/de/diagrams/node-mirrorvariant.png"><img src="../images/de/diagrams/node-mirrorvariant.png" width="334" alt="SpiegelnVariante-Knotendiagramm"></a></p>

Verdrahte ein Zufall-Pro-Punkt-Feld in Index für eine frische Ziehung pro Kopie; Original behalten behält das ungespiegelte Original. Deckt die reinen Reflexionsgruppen ab (pm/pg/cm)

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ SpiegelnVariante


## Eingänge

- **Sammlung** (beliebig) — die Menge der Mitglieder, aus der ausgewählt wird.
- **Punkte** (Punkt) — die Zielorte; auf jedem landet ein gespiegeltes Paar.
- **Basispunkt** (Punkt) — die Stelle an jedem Mitglied, die auf dem Ort landet; Standard ist sein Schwerpunkt.
- **Achse A** (Punkt) — erster Punkt, der die Spiegelachse festlegt; halte ihn durch die Basis.
- **Achse B** (Punkt) — zweiter Punkt, der die Spiegelachse festlegt.
- **Original behalten** (An/Aus) — behält zusätzlich das ungespiegelte Original neben der Spiegelung.
- **Index** (beliebig) — welches Mitglied jede Kopie zieht (0-basiert, umlaufend); eine Zahl, ein Pro-Kopie-Feld oder eine **Liste** (ein Index pro Kopie).

## Ausgänge

- **Geometrie** (beliebig) — die gespiegelten Paare als Liste, jede Kopie ihre eigene Gruppe.

## Der Index-Eingang — ein Mitglied oder eine Pro-Kopie-Ziehung

**Index** (typisiert *beliebig*) wählt, welches Mitglied der **Sammlung** für jedes der gespiegelten Paare verwendet wird:

- **Eine Zahl** — beide verwenden dieses eine Mitglied (0-basiert, umlaufend).
- **Ein Zufall-„Pro Punkt"-Feld** — jede Kopie zieht unabhängig ihr eigenes Mitglied.

## Siehe auch

- [Spiegeln](node-mirror) — die Einzelform-Version · [PlatzierenVariante](node-placevariant) · [DrehenVariante](node-rotatevariant) · [DrehenSpiegelnVariante](node-rotatemirrorvariant) — dieselbe Idee platziert, gedreht oder beides.
- [Sammeln](node-collect) — die Sammlung aufbauen · [Zufall](node-random) — ein anderes Mitglied pro Kopie über **Index** · [Listen & Sammlungen](lists-collections)
