<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Nach Typ trennen

‹ Vorherige: [Kontrollpunkte](node-control-points) | Nächste: [Nach Fläche behalten](node-filter-by-area) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1>Nach Typ trennen (Knoten)</h1>
<!-- icon pending: ../images/icons/node-separate-by-type.png — Blossom to design + upload -->

*Geometrie in ihre losen Punkte, offenen Kurven und geschlossenen Regionen aufteilen.*

<p align="center"><a href="../images/de/diagrams/node-separate-by-type-effect.png"><img src="../images/de/diagrams/node-separate-by-type-effect.png" width="560" alt="Ein gemischtes Bündel (ein Punkt, eine offene Kurve, eine geschlossene Region), aufgeteilt in drei Akzentströme mit den Beschriftungen Punkte, Kurven, Regionen."></a></p>

<p align="center"><a href="../images/de/diagrams/node-separate-by-type.png"><img src="../images/de/diagrams/node-separate-by-type.png" width="334" alt="Nach Typ trennen-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Nach Typ trennen


Sortiert ein gemischtes Bündel Geometrie nach Art in drei saubere Ströme — damit du jeden an einen anderen nachgelagerten Knoten leiten kannst (nur die Regionen füllen, sagen wir, oder nur bei den Punkten Duplikate entfernen).

## Eingänge

- **Geometrie** (beliebig) — die zu trennende gemischte Geometrie.

## Ausgänge

- **Punkte** (Punkt) — die losen Punkte.
- **Kurven** (Kurve) — die offenen (nicht geschlossenen) Konturen
- **Regionen** (Region) — die geschlossenen Konturen
