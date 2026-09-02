<!-- breadcrumb -->
[Start](Home) › Daten

‹ Vorherige: [Schnittpunkte](node-intersection-points) | Nächste: [Segment zerlegen](node-explode-segment) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-data.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Daten-Knoten</h1>

*Die Kategorie Daten der Knotenpalette.*

Füge diese über **Daten** im Knotenmenü hinzu. Jeder Eintrag verlinkt zu seiner eigenen Seite.

<img src="../images/icons/node-explode-segment.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Segment zerlegen](node-explode-segment)** — die zwei Endpunkte eines Segments (Anfang, Ende).

<img src="../images/icons/node-explode-line.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Linie zerlegen](node-explode-line)** — die zwei definierenden Punkte einer unendlichen Linie.

<img src="../images/icons/node-explode-ray.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Strahl zerlegen](node-explode-ray)** — der Ursprung eines Strahls und ein Punkt entlang von ihm.

<img src="../images/icons/node-explode-arc.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bogen zerlegen](node-explode-arc)** — das Zentrum, die Endpunkte und der Radius eines Bogens.

<img src="../images/icons/node-explode-circle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Kreis zerlegen](node-explode-circle)** — das Zentrum und der Radius eines Kreises.

<img src="../images/icons/node-explode-polygon.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Rechteck / Polygon zerlegen](node-explode-polygon)** — die Eckpunkte und Kantensegmente einer geschlossenen Form.

<img src="../images/icons/node-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Scheitel](node-vertices)** — die Eckpunkte einer Region oder Kurve, als Punkte; verdrahte mit Vorschau, um Ecken zu inspizieren oder Duplikate aufzuspüren.

<img src="../images/icons/node-control-points.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Kontrollpunkte](node-control-points)** — die Bézier-Kontrollpunkte aller kubischen Kanten, als Punkte (leer für Linien-/Bogenkanten).

<img src="../images/icons/node-separate-by-type.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Nach Typ trennen](node-separate-by-type)** — teilt Geometrie in ihre losen Punkte, offenen Kurven und geschlossenen Regionen.

<img src="../images/icons/node-filter-by-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Nach Fläche behalten](node-filter-by-area)** — behält oder verwirft geschlossene Regionen nach Fläche (Min/Max; Max 0 = keine Obergrenze); Punkte und offene Kurven laufen durch zu Behalten.

<img src="../images/icons/node-filter-by-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Jedes N-te behalten](node-filter-by-index)** — behält jedes N-te Element und verwirft den Rest (Jedes setzt den Schritt, Versatz die Phase); beide Ausgänge sind live.

<img src="../images/icons/node-keep-range.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bereich behalten](node-keep-range)** — behält einen zusammenhängenden Lauf von Elementen (Start bis Start+Anzahl); der Rest geht an Abgelehnt.

<img src="../images/icons/node-keep-by-pattern.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Nach Muster behalten](node-keep-by-pattern)** — behält Elemente per Textmaske (0/1 oder T/F) oder Indexliste, verdrahtet von einem Text-Knoten; der Rest geht an Abgelehnt.
<img src="../images/icons/node-math.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Rechnen](node-math)** — kombiniert zwei Zahlen (Addieren / Subtrahieren / Multiplizieren / Dividieren) aus einem Inline-Aufklappmenü; schützt vor Division durch null und nicht-endlichen Ergebnissen.

<img src="../images/icons/node-separate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[XY trennen](node-separate-xy)** — teilt einen Punkt in seine X- und Y-Zahlen (zwei Zahlenausgänge).

<img src="../images/icons/node-distance.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Abstand](node-distance)** — der geradlinige Abstand zwischen zwei Punkten, als Zahl; eine Spanne messen, statt sie abzuleiten (etwa der zweite Scheitel eines Sechsecks).

<img src="../images/icons/node-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Länge](node-length)** — die Gesamtlänge der Eingangskurven: ein Segment, ein Bogen oder der Umfang einer ganzen Kontur (Linien- + Bogenstücke summiert).

<img src="../images/icons/node-angle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Winkel](node-angle)** — der Innenwinkel an einem Scheitel zwischen zwei Schenkeln (Scheitel→A, Scheitel→B), in Grad 0–180; gleiche Einheiten wie der Winkel von Drehen.

<img src="../images/icons/node-radius.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Radius](node-radius)** — der Radius eines Kreises oder Bogens (exakt), oder die Länge eines Segments, als Zahl herausgezogen.

<img src="../images/icons/node-area.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Fläche](node-area)** — die gesamte umschlossene Fläche der Eingangsregionen als Zahl (Löcher subtrahiert, Bögen exakt); das Flächen-Gegenstück zu Länge.

<img src="../images/icons/node-collect.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sammeln](node-collect)** — fasst Eingänge in eine Liste zusammen; jedes Element bleibt getrennt (wächst um einen Sockel, während du verbindest).

<img src="../images/icons/node-item-at-index.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Element bei Index](node-item-at-index)** — zieht ein Element per Position aus einer Liste (0-basiert; negativ zählt vom Ende).

<img src="../images/icons/node-list-length.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Listenlänge](node-list-length)** — wie viele Elemente eine Liste/Sammlung enthält (jede Region, Kurve, jeder Punkt oder Strahl ist ein Element, dieselbe Aufteilung, die Element bei Index verwendet); speise sie in ein Zufall-Max oder eine Muster-Anzahl.

<img src="../images/icons/node-reverse.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Umkehren](node-reverse)** — kehrt die Reihenfolge der Elemente in einer Liste um.

<img src="../images/icons/node-shift.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Zyklisch verschieben](node-shift)** — dreht die Listenreihenfolge um Betrag, umlaufend (positiv verschiebt vordere Elemente nach hinten).

<img src="../images/icons/node-sort.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Sortieren](node-sort)** — ordnet Elemente nach Fläche, X, Y, Radius oder Winkel; Absteigend kehrt es um.

<img src="../images/icons/node-dedupe.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Duplikate entfernen](node-dedupe)** — entfernt funktional identische doppelte Formen (gleiche Form, gleicher Ort, innerhalb einer Toleranz), behält die erste; z. B.

<img src="../images/icons/node-weld-vertices.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Scheitel verschweißen](node-weld-vertices)** — verschmilzt zusammenfallende Scheitel innerhalb jeder Kontur und entfernt die dabei entstehenden Kanten der Länge null (Toleranz legt fest, wie nah); die Lösung für Verrundungen, die an doppelten Punkten scheitern.

<img src="../images/icons/node-cleanup.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bereinigen](node-cleanup)** — entfernt Nadel-/Splitter-Artefakte: verschweißt zusammenfallende Scheitel, entfernt Spitzen (die Whisker, die ein fast-tangentialer boolescher Zuschnitt hinterlässt) und verwirft Konturen unter einer Mindestfläche.

<img src="../images/icons/node-select-outer-edges.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Außenkanten auswählen](node-select-outer-edges)** — der Umriss des Eingangs: jede Kante mit nur einem Nachbarn (innere/geteilte Kanten haben zwei).

<img src="../images/icons/node-mark-as-seam.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Als Naht markieren](node-mark-as-seam)** — markiert die gegebenen Kanten (z. B. aus Außenkanten auswählen) als Nähte, damit Verschweißen Kachel-/Kopiegrenzen auflösen kann.
