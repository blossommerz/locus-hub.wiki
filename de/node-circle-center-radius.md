<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Kreis: Zentrum + Radius

‹ Zurück: [Kreis: Zentrum + Punkt](node-circle-center-point) | Weiter: [Kreis: 3 Punkte](node-circle-3-points) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-circle-center-radius.png" width="60" alt="Kreis: Zentrum + Radius – Knotensymbol">&nbsp;&nbsp;&nbsp;Kreis: Zentrum + Radius (Knoten)</h1>

*Ein Kreis an jedem Zentrum; Radius aus einer Zahl, dem Radius eines Bogens/Kreises oder der Länge eines Segments; oder verdrahte ein Wert-Feld in Radius für bildgesteuerte Halbtöne pro Kreis.*

<p align="center"><a href="../images/de/diagrams/node-circle-center-radius.png"><img src="../images/de/diagrams/node-circle-center-radius.png" width="334" alt="Kreis: Zentrum + Radius – Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Kreis: Zentrum + Radius


## Eingänge

- **Zentrum** (Punkt) — der Mittelpunkt jedes Kreises.
- **Radius** (beliebig) — der Radius in **mm** — eine Zahl, eine **Liste** (ein Radius pro Zentrum), ein Wert-Feld, oder übernommen vom Radius eines anderen Bogens/Kreises oder der Länge eines Segments.

## Ausgänge

- **Geometrie** (Region) — ein vollständiger Kreis pro Zentrum, jeder seine **eigene Region**. Überlappende Kreise bleiben getrennte Formen, keine Even-Odd-Ausschnitte.

## Der Eingang Radius

Der Sockel **Radius** ist vom Typ *beliebig*, er nimmt also Farbe und Form dessen an, was du anschließt — und der Knoten liest aus jedem Typ auf seine eigene Weise einen Radius.

### Eine Zahl

<p align="center"><a href="../images/de/diagrams/node-circle-radius-number.png"><img src="../images/de/diagrams/node-circle-radius-number.png" width="380" alt="Radius aus einer Zahl"></a></p>

Verdrahte eine Zahl — eingetippt in den Radius-Wert, oder gespeist von einem [Schieberegler](node-slider)-, [Zahl](node-number)- oder [Rechnen](node-math)-Knoten. Jedes Zentrum erhält einen Kreis mit genau diesem Radius.

### Ein Kreis

<p align="center"><a href="../images/de/diagrams/node-circle-radius-circle.png"><img src="../images/de/diagrams/node-circle-radius-circle.png" width="380" alt="Radius aus einem Kreis"></a></p>

Verdrahte einen weiteren Kreis (eine *Region*). Der Knoten liest den exakten Radius dieses Kreises und verwendet ihn wieder — direkt gelesen, nie gemessen oder abgetastet — sodass viele Kreise alle mit einem Master übereinstimmen können.

### Ein Bogen oder ein Segment

<p align="center"><a href="../images/de/diagrams/node-circle-radius-curve.png"><img src="../images/de/diagrams/node-circle-radius-curve.png" width="380" alt="Radius aus einem Bogen oder Segment"></a></p>

Verdrahte eine *Kurve*. Von einem **Bogen** übernimmt der Knoten den Radius des Bogens; von einem geraden **Segment** übernimmt er die Länge des Segments. So oder so wird diese Distanz zum Radius.

### Zwei oder mehr Punkte

<p align="center"><a href="../images/de/diagrams/node-circle-radius-points.png"><img src="../images/de/diagrams/node-circle-radius-points.png" width="380" alt="Radius aus zwei oder mehr Punkten"></a></p>

Verdrahte eine Liste von *Punkten*. Bei zwei Punkten verwendet der Knoten den Abstand zwischen ihnen; bei drei oder mehr verwendet er ihren durchschnittlichen Abstand vom Schwerpunkt — einen mittleren Radius.

### Ein Wert-Feld

<p align="center"><a href="../images/de/diagrams/node-circle-radius-field.png"><img src="../images/de/diagrams/node-circle-radius-field.png" width="380" alt="Radius aus einem Wert-Feld"></a></p>

Verdrahte ein Wert-*Feld* (zum Beispiel [Bildabtastung](node-image-sample) → [Kurven-Mapper](node-graph-mapper)). Der Radius jedes Kreises wird an seinem eigenen Zentrum aus dem Feld abgetastet, sodass ein Raster von Zentren zu einem Halbton wird — Punkte, deren Größe vom lokalen Tonwert bestimmt wird.

### Eine Liste von Radien

Verdrahte eine **Liste** von Zahlen, und die Kreise übernehmen je einen Radius, index-für-index mit den Zentren gepaart — etwa eine [Reihe](node-series), die durch etwas [Rechnen](node-math) läuft. So wächst eine [Phyllotaxis](phyllotaxis)-Streuung ihre Blüten: die √-Index-Radien, die die Punkte platzieren, bestimmen auch die Größe der Kreise.

## Siehe auch

- **In der Modellansicht:** [Zirkelkreis](draw-compass-circle) — denselben Kreis direkt auf der Leinwand zeichnen.
- [Bildabtastung](node-image-sample) · [Kurven-Mapper](node-graph-mapper) · [Zufall](node-random) — Wert-Feld-Quellen für den Eingang **Radius**.
- [Feldfähige Knoten](field-nodes) — welche Eingänge ein Feld lesen können · [Die Halbton-Pipeline](pipeline)
