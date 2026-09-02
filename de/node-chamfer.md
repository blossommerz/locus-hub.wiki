<!-- breadcrumb -->
[Home](Home) › [Transformieren](nodes-transform) › Fase

‹ Vorheriges Thema: [Verrundung](node-fillet) | Nächstes Thema: [Muster](node-array) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-chamfer.png" width="60" alt="Fase-Knoten-Icon">&nbsp;&nbsp;&nbsp;Fase (Knoten)</h1>

*Ecken mit geraden Kanten abschrägen (der gerade Vetter der Verrundung); Kanten = Fasensegmente pro Ecke (1 = eine flache Fase, höher = eine facettierte Rundung).*

<p align="center"><a href="../images/de/diagrams/node-chamfer-effect.png"><img src="../images/de/diagrams/node-chamfer-effect.png" width="500" alt="Fase-Effekt: ein scharfes Rechteck (durchscheinend) mit flach abgeschnittenen Ecken, der Abstand markiert durch eine Linie von einer Ecke senkrecht zum Schnitt."></a></p>

<p align="center"><a href="../images/de/diagrams/node-chamfer.png"><img src="../images/de/diagrams/node-chamfer.png" width="334" alt="Fase-Knotendiagramm"></a></p>

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Fase


## Eingänge

- **Geometrie** (beliebig) — die Form(en), deren Ecken abgeschrägt werden.
- **Abstand** (Zahl) — wie weit jede Ecke zurückgeschnitten wird, in **mm**.
- **Kanten** (Zahl) — Fasensegmente pro Ecke (1 = eine flache Fase, höher = eine facettierte Rundung).

## Ausgänge

- **Geometrie** (beliebig) — die eckenabgeschrägte Geometrie.
