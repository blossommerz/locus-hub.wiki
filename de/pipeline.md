<!-- breadcrumb -->
[Home](Home) › Die Halbton-Pipeline

‹ Zurück: [Phyllotaxis](phyllotaxis) | Weiter: [Feldbewusste Knoten](field-nodes) ›

# Bildgesteuerte Felder

<!-- /breadcrumb -->

# Die Halbton-Pipeline

*Geometrie von einem Bild aus steuern — Bild → Bildabtastung → Kurven-Mapper → ein feldbewusster Knoten → Realisieren.*

Locus kann Geometrie von einem **Bild** aus steuern, sodass ein Foto oder Verlauf zu einem
Feld aus variierenden Punkten, Linien oder Kacheln wird — ein Halbton. Es ist eine kleine,
kombinierbare Kette aus Knoten.

## Die Kette

1. **Bild** — ein Rasterbild in den Knotengraphen laden.
2. **Bildabtastung** — die Helligkeit des Bildes (oder einen bestimmten Kanal) in ein
   **Wert-Feld** einlesen: eine Funktion, die für jeden Punkt im Raum eine Zahl zurückgibt,
   basierend auf dem dortigen Pixel. Sie regelt, wie sich das Bild über dein Design
   umschließt oder streckt.
3. **Kurven-Mapper** — diese Werte durch eine editierbare Kurve umbilden (wie Photoshops
   Kurven), mit Ausgang min/max — so steuerst du, wie sich Helligkeit auf deinen Effekt
   abbildet. Er hat einen Vorschau-Schalter für den Feld-Geist auf der Leinwand.
4. **Ein feldbewusster Knoten** — speise das Feld in einen Knoten ein, der eines akzeptiert
   (Skalieren, Versatz, Kreisradius, Drehwinkel, Platzieren, …). Der Knoten tastet das Feld
   **pro Element** ab und gibt jeder Form einen Wert basierend darauf, wo sie sitzt.
5. **[Realisieren](realize)** — das entstehende Geometriefeld real machen.

## Das kanonische Beispiel

<p align="center"><a href="../images/de/diagrams/pipeline-placement.png"><img src="../images/de/diagrams/pipeline-placement.png" width="70%" alt="Modellierfläche: ein weiches radiales Verlaufsbild, platziert durch seine zwei unteren Eckpunkte, beschriftet mit LL und LR, mit einem einzelnen kleinen Quadratumriss am Ursprung"></a></p>

<p align="center"><a href="../images/de/diagrams/pipeline-array.png"><img src="../images/de/diagrams/pipeline-array.png" width="70%" alt="Das einzelne Quadrat, angeordnet zu einem 21-mal-21-Raster von Quadraten, das die Bildfläche abdeckt, mit markierten Eckpunkten LL und LR"></a></p>

<p align="center"><a href="../images/de/diagrams/pipeline-graph.png"><img src="../images/de/diagrams/pipeline-graph.png" width="100%" alt="Der Knotengraph: referenzierte Punkte LL und LR fließen in einen Bild-Knoten mit Verlaufs-Miniaturbild, dann in Bildabtastung; eine referenzierte Quadrat-Region fließt in Muster; Muster fließt in Skalierens Geometrie-Eingang und das Bildfeld in Skalierens Skalieren-Eingang; Skalieren fließt in eine Vorschau, mit Vorschauen auch auf dem Bild und dem Muster"></a></p>

<p align="center"><a href="../images/de/diagrams/pipeline-result.png"><img src="../images/de/diagrams/pipeline-result.png" width="70%" alt="Das Halbton-Ergebnis: ein Feld schwarzer Quadrate, groß in der hellen Mitte und zu winzigen Punkten hin zu den dunklen Rändern verjüngend, mit markierten Eckpunkten LL und LR"></a></p>

Ein Raster kleiner Formen → **Skalieren**, gesteuert von einem Bildfeld → jede Form wird
nach lokaler Helligkeit skaliert = ein klassischer Halbton. Tausche Skalieren gegen Drehen
oder Versatz, und dasselbe Bild steuert einen anderen Effekt. Hier ist es von Anfang bis
Ende.

**1 — Das Bild platzieren und das Motiv zeichnen.** Referenziere zwei Punkte als untere Ecken des Bildes (LL, LR), dann zeichne ein kleines Quadrat am Ursprung — die zu wiederholende Form.

**2 — Das Quadrat über das Bild anordnen.** Ein **Muster**-Knoten füllt die Bildfläche mit Kopien — hier ein 21×21-Raster mit 11 mm Abstand.

**3 — Der Knotengraph.** Die referenzierte **Quadrat-Region** speist **Muster**; die Helligkeit des Bildes (**Bild → Bildabtastung**) speist den *Skalieren*-Eingang von **Skalieren**; **Muster** speist die *Geometrie* von **Skalieren**. Skalieren tastet das Feld pro Kopie ab. (Dieses minimale Beispiel zeigt jede Stufe als Vorschau und überspringt den optionalen Kurven-Mapper.)

**4 — Das Ergebnis.** Jede Kopie wird nach der Helligkeit darunter skaliert — groß, wo das Bild hell ist, schrumpfend auf nichts, wo es dunkel ist. Ein Halbton.

## Weiter

Siehe [Feldbewusste Knoten](field-nodes) dafür, welche Eingänge ein Feld lesen.
