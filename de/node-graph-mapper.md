<!-- breadcrumb -->
[Start](Home) › [Bild & Felder](nodes-image-fields) › Kurven-Mapper

‹ Zurück: [Bildabtastung](node-image-sample) | Weiter: [Kombinieren](nodes-combine) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-graph-mapper.png" width="60" alt="Kurven-Mapper – Knotensymbol">&nbsp;&nbsp;&nbsp;Kurven-Mapper (Knoten)</h1>

*Bildet einen Wert (oder ein Feld) durch eine editierbare Kurve im Photoshop-Kurven-Stil um; ziehe Punkte am Knoten, skaliere in Ausgang min/max.*

<p align="center"><a href="../images/de/diagrams/node-graph-mapper-effect.png"><img src="../images/de/diagrams/node-graph-mapper-effect.png" width="360" alt="Eine Umbildungskurve in einem Diagrammfeld: die Eingangsachse läuft von 0 bis 1, die Ausgangsachse von Ausgang Min bis Ausgang Max, mit ziehbaren Kontrollpunkten auf einer S-Kurve."></a></p>

<p align="center"><a href="../images/de/diagrams/node-graph-mapper.png"><img src="../images/de/diagrams/node-graph-mapper.png" width="334" alt="Kurven-Mapper – Knotendiagramm"></a></p>

**Kategorie:** [Bild & Felder](nodes-image-fields) · **Hinzufügen-Menü:** Bild & Felder ▸ Kurven-Mapper


## Eingänge

- **Eingang** (beliebig) — die durch die Kurve umzubildende Zahl oder das Feld.
- **Ausgang min.** (Zahl) — das untere Ende des Ausgangsbereichs.
- **Ausgang max.** (Zahl) — das obere Ende des Ausgangsbereichs.
- **Vorschau** (an/aus) — schaltet die Inline-Kurvenvorschau um.

## Ausgänge

- **Ausgang** (beliebig) — der umgebildete Wert oder das Feld.

## Der Eingang In — ein Wert oder ein Feld

**Eingang** ist vom Typ *beliebig*:

- **Eine einzelne Zahl** — durch die Kurve umgebildet und als eine Zahl zurückgegeben (skaliert in Ausgang Min / Max).
- **Ein Wert-Feld** — die Kurve wird in das Feld hineinkomponiert, sodass ein ganzes bildgesteuertes Feld umgebildet herauskommt, bereit für einen feldfähigen Eingang wie den Radius eines Kreises oder den Winkel° von Drehen.

## Siehe auch

- [Bildabtastung](node-image-sample) — das Bildfeld, das dieser Knoten umbildet · [Zufall](node-random) — eine weitere Wert-Feld-Quelle.
- [Feldfähige Knoten](field-nodes) — welche Eingänge ein Feld lesen können · [Die Halbton-Pipeline](pipeline)
