<!-- breadcrumb -->
[Start](Home) › [Konstruieren](nodes-construct) › Punkt auf Kurve

‹ Vorherige: [Teilen](node-divide) | Nächste: [Punkt auf Ellipse](node-point-on-ellipse) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-point-on-curve.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-point-on-curve.png" width="60" alt="Punkt auf Kurve-Knotensymbol">&nbsp;&nbsp;&nbsp;Punkt auf Kurve (Knoten)</h1>

*Ein Punkt, der entlang einer Kurve reitet — `t` ist ein Bruchteil (0–1) auf einem Segment, ein Winkel (Bogenmaß) auf einem Kreis oder Bogen, ein Abstand entlang eines Strahls oder ein vorzeichenbehafteter Abstand entlang einer unendlichen Linie.*

<p align="center"><img src="../images/de/diagrams/node-point-on-curve.png" width="334" alt="Punkt auf Kurve-Knotendiagramm"></p>

**Kategorie:** [Konstruieren](nodes-construct) · **Hinzufügen-Menü:** Konstruieren ▸ Punkt auf Kurve

## Eingänge

- **Kurve** (Kurve) — der Träger, auf dem der Punkt reitet: ein Segment, Strahl, eine unendliche Linie, ein Kreis oder Bogen.
- **t** (Zahl, editierbar) — wo entlang des Trägers der Punkt sitzt. Was `t` *bedeutet*, folgt dem Träger und entspricht genau dem Gleiter der Modellierungsansicht:
  - **Segment** — ein **Bruchteil** von 0 (Anfang) bis 1 (Ende).
  - **Kreis** oder **Bogen** — ein **Winkel** im Bogenmaß.
  - **Strahl** — ein **Abstand** vom Anfang des Strahls.
  - **Unendliche Linie** — ein **vorzeichenbehafteter Abstand** entlang der Linie von ihrem Ankerpunkt (in beide Richtungen).

## Ausgänge

- **Punkt** (Punkt) — der Punkt bei `t` auf der Kurve. Ein Punkt pro Kurve; verdrahte eine Liste von Kurven, oder steuere `t` von einem [Schieberegler](node-slider), um viele zu bestreichen.

## Siehe auch

- **In der Modellierungsansicht:** [Punkt auf Objekt](construct-point-on-object) — platziere denselben gleitenden Punkt direkt auf der Zeichenfläche.
- [In Knoten umwandeln](convert-to-nodes) gibt diesen Knoten aus, wenn ein Gleiter neu aufgebaut wird; der `t`-Wert kommt als externer **Schieberegler** heraus, sodass der Punkt anpassbar bleibt.
- Für einen Punkt, der auf einer **Ellipse** reitet, siehe [Punkt auf Ellipse](node-point-on-ellipse) — eine Ellipse hat keine analytische Kurve zum Reiten, daher nimmt sie stattdessen die drei Achsenpunkte.
