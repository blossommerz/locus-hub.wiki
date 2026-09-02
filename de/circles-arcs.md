<!-- breadcrumb -->
[Home](Home) › Kreise & Bögen

‹ Zurück: [Linien, Strahlen & Segmente](lines) | Weiter: [Ellipsen](ellipses) ›

# Modellieren — Zeichnen

<!-- /breadcrumb -->

# Kreise & Bögen

*Zeichne Kreise über Zentrum-und-Punkt, über Zirkelradius oder durch drei Punkte, und schwenke exakte Bögen.*

<p align="center"><a href="../images/de/diagrams/circle-methods.png"><img src="../images/de/diagrams/circle-methods.png" width="100%" alt="Drei Wege, einen Kreis zu bauen. Kreis: Zentrum + Punkt — ein Zentrum und ein Punkt auf dem Kreis, verbunden durch eine Radius-Speiche. Kreis: Zentrum + Radius — der Radius von einem anderen Objekt übernommen: ein Quellkreis gibt seinen Radius an den neuen Kreis weiter. Kreis: Durch 3 Punkte — der Umkreis, der durch drei Punkte verläuft. Der erzeugte Kreis ist blau; definierende Punkte und Quellgeometrie sind dunkel."></a></p>

Kreise und Bögen sind in Locus exakt — sie bleiben durchgehend echte Kreisgeometrie, statt durch viele kurze Kanten angenähert zu werden. Diese Präzision ist es, die Boolesche Operationen, Versätze und Export sauber ausfallen lässt.

## Kreis durch Zentrum und Punkt

Der direkteste Kreis: klicke ein Zentrum, dann klicke einen zweiten Punkt, der auf dem Kreis liegt. Der Abstand zwischen ihnen ist der Radius. Da beide live Punkte sind, verändert das Ziehen von einem der beiden die Größe oder Position des Kreises, und alles, was darauf aufbaut, folgt.

## Kreis durch Zentrum und Radius (der Zirkel)

Der Zirkelkreis setzt seinen Radius aus einem **Wert** statt aus einem Punkt auf dem Kreis. Klicke ein Zentrum, dann liefere den Radius auf einem von zwei Wegen:

- Tippe eine **Zahl** ein.
- Ziehe den Radius aus einem bestehenden Objekt — klicke ein Segment an (seine Länge wird zum Radius) oder einen anderen Kreis oder Bogen (dessen Radius wird zum Radius).

Wenn du den Radius aus einem anderen Objekt ziehst, bleibt die Verknüpfung live: verändere die Größe dieser Quelle, und jeder daraus gebaute Zirkelkreis verändert sich ebenfalls. So hältst du eine Familie von Kreisen auf eine gemeinsame, bearbeitbare Größe festgelegt.

## Kreis durch drei Punkte (Umkreis)

Klicke drei Punkte, und Locus zeichnet den einen Kreis, der durch alle drei verläuft — den Umkreis. Sein Zentrum und Radius werden aus den drei Punkten abgeleitet, sodass er live bleibt, während du sie ziehst. Liegen die drei Punkte auf einer geraden Linie, gibt es keinen Kreis zu zeichnen, und dieser Fall wird einfach übersprungen.

## Das Werkzeug Bogen

<p align="center"><a href="../images/de/diagrams/arc-winding.png"><img src="../images/de/diagrams/arc-winding.png" width="70%" alt="Dieselben Zentrum-, Start- und Endpunkte in beiden Feldern. Kleiner Bogen: den Cursor den kurzen Weg zu führen legt den kürzeren Bogen fest (der alternative, längere Bogen ist gestrichelt gezeigt). Großer Bogen: den langen Weg zu führen legt den längeren Bogen fest (der kürzere gestrichelt). Ein Pfeil zeigt die Führungsrichtung entlang des festgelegten Bogens."></a></p>

Ein Bogen ist ein Teil eines Kreises. Klicke ein Zentrum, dann einen Startpunkt, dann **führe den Cursor**, um den Bogen bis zu seinem Ende zu schwenken — der Bogen zeigt sich live in der Vorschau, während du dich bewegst, und der Klick legt ihn fest. Der Radius ergibt sich aus dem Abstand Zentrum–Start.

Die Führung gibt dir die Kontrolle darüber, in welche Richtung der Bogen geht. Schwenke den kurzen Weg für den kleinen Bogen, oder führe den Cursor den langen Weg herum, um den großen Bogen festzulegen. (Wird ein Bogen stattdessen aus einer festen Menge von drei Punkten gebaut, nimmt er den kurzen Weg zwischen ihnen.)

## Einen Kreis oder eine Ellipse füllen

Ein ganzer Kreis (oder eine [Ellipse](ellipses)) ist ein vollwertiges **füllbares** Objekt — du musst ihn nicht in eine Regionsschleife einwickeln, um ihm eine Füllung zu geben. Zwei Wege dazu:

- Wähle den Kreis aus und nutze das Werkzeug **Region**, oder
- Wähle das Werkzeug **Füllung** und klicke **innerhalb** des Kreises.

So oder so füllt Locus die geschlossene Kurve an Ort und Stelle. Sein Füllungs-Farbfeld erscheint dann im Stilstreifen der Ebenen, sein Inneres wird klick-auswählbar, und die Füllung **exportiert nach SVG** (siehe [SVG exportieren](export-svg)). Wenn Kreise ineinander verschachtelt sind, füllt ein Klick mit dem Füllung-Werkzeug den **kleinsten** Kreis, der den Klick umschließt.

> [!TIP]
> Da Kreise und Bögen exakt bleiben, geht eine Boolesche Operation zwischen ihnen als Bögen ins Rundtrip — nicht als Polygon-Näherung — und auch Versätze und SVG-Export bleiben exakt. Greife immer dann zu echten Bögen statt zu vielseitigen Polygonen, wenn Präzision zählt.

## Verwandt

- **Im Knotengraphen:** [Kreis: Zentrum + Punkt](node-circle-center-point) · [Kreis: Zentrum + Radius](node-circle-center-radius) · [Kreis: 3 Punkte](node-circle-3-points) · [Bogen](node-arc) — dieselben Kreise und Bögen als Knoten bauen.
