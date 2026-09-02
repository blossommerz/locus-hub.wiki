<!-- breadcrumb -->
[Home](Home) › Realisieren

‹ Zurück: [Ausgang](node-cluster-output) | Weiter: [Referenz](reference) ›

# Brücke zwischen Modellieren und Knoten

<!-- /breadcrumb -->

# Realisieren — Knotengraph ins Modell

*Der Realisieren-Knoten macht die Geometrie des Knotengraphen im Modellierfenster real.*

<p align="center"><a href="../images/de/diagrams/realize-reference-bridge.png"><img src="../images/de/diagrams/realize-reference-bridge.png" width="100%" alt="Datenfluss über die Grenze Modellieren | Knoten: Ein gezeichnetes Objekt im Modellierfenster wird von einem Referenz-Knoten in den Knotengraphen gezogen (ein lebender Zeiger, Modell → Knotengraph), fließt durch Knotenoperationen und erreicht einen Realisieren-Knoten, dessen Ausgang als realisierte Geometrie zurück ins Modell gesendet wird, die der Knotengraph verwaltet (Knotengraph → Modell). Referenz und Realisieren sind die beiden entgegengesetzt gerichteten Brücken zwischen den Fenstern."></a></p>

**Realisieren** ist einer der beiden Brückenknoten. Er nimmt, was immer ein Zweig des
Knotengraphen erzeugt, und **materialisiert es als reale Objekte** im Modellierfenster — einen live
sichtbaren Ausgang, den du sehen, gestalten und exportieren kannst.

## Wie es funktioniert

Verdrahte die Geometrie, die du willst, in einen **Realisieren**-Knoten. Sein Ergebnis erscheint im Modell als
verwaltete Objekte — „verwaltet" bedeutet, dass der Knotengraph sie besitzt: Sie aktualisieren sich, wenn sich der Knotengraph
aktualisiert, und das Entfernen des Realisieren-Knotens entfernt die von ihm erzeugten Objekte.

Gib dem Knoten einen Namen (Doppelklick auf seine Kopfzeile); die von ihm erzeugten Objekte übernehmen
diesen Namen im Ebenen-Bedienfeld, sodass ein gut benanntes Realisieren die Modellseite ordentlich hält.

## Realisieren ist der übliche Endpunkt

Die meisten Knotengraphen enden in einem Realisieren-Knoten — so wird aus einem parametrischen Netzwerk etwas,
das du tatsächlich exportieren und nutzen kannst. Du kannst mehrere haben, die jeweils einen anderen Teil eines
Designs realisieren.

## Wenn du das Ergebnis von Hand bearbeiten willst

Ein realisiertes Objekt wird vom Knotengraphen gesteuert, sodass du es im Modell nicht frei bearbeiten kannst. Um
es in freie, editierbare Geometrie loszuschneiden, nutze **[Backen](bake)**.

## Die passende Richtung

Das Gegenstück zu Realisieren ist **[Referenz](reference)** — wo Realisieren den
Knotengraphen real macht, richtet Referenz den Knotengraphen *auf* etwas bereits Reales.
