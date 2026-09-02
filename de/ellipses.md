<!-- breadcrumb -->
[Home](Home) › Ellipsen

‹ Zurück: [Kreise & Bögen](circles-arcs) | Weiter: [Zirkel & Lineal](compass-straightedge) ›

# Modellieren — Zeichnen

<!-- /breadcrumb -->

# Ellipsen

*Zeichne exakte Ellipsen und elliptische Bögen aus einem Zentrum und zwei Achsenpunkten.*

<p align="center"><a href="../images/de/diagrams/ellipse-tools.png"><img src="../images/de/diagrams/ellipse-tools.png" width="72%" alt="Links: eine Ellipse aus drei Punkten — ein Zentrum, ein Hauptachsenpunkt (die Speiche zu ihm legt den langen Radius und die Neigung fest) und ein Nebenachsenpunkt (der kurze Radius). Rechts: ein elliptischer Bogen auf derselben Ellipse, von einem Startpunkt zu einem Endpunkt geschwenkt mit einem Führungspfeil; der Rest der Ellipse ist gestrichelt gezeigt."></a></p>

Ellipsen sind in Locus vollwertige Konstruktionsobjekte, gleichrangig neben Kreisen und Bögen. Du baust sie aus drei Punkten, sie werden exakt gerendert und bleiben vollständig live — richte einen der definierenden Punkte neu aus, und die Ellipse formt sich um.

## Das Werkzeug Ellipse

Eine Ellipse wird durch drei Punkte definiert: ein **Zentrum**, einen Punkt auf der **Hauptachse** (der den langen Radius und die Neigung festlegt) und einen **Nebenachsenpunkt** (dessen Abstand von der Hauptachse den kurzen Radius festlegt). Klicke diese drei nacheinander an, und Locus zeichnet die gefüllte Ellipse.

Alle drei Punkte bleiben bearbeitbar und neu zuweisbar, sodass die Ellipse nie „gebacken" ist — ziehe das Zentrum, um sie zu verschieben, ziehe den Hauptachsenpunkt, um sie zu verlängern oder zu drehen, ziehe den Nebenachsenpunkt, um sie zu verdicken oder abzuflachen.

## Das Werkzeug Elliptischer Bogen

Ein elliptischer Bogen ist ein offenes Stück einer Ellipse. Er beginnt mit denselben drei Formpunkten — Zentrum, Hauptachse, Nebenachse — und nimmt dann einen **Start**- und einen **End**punkt auf der Ellipse. Klicke die drei Formpunkte, dann einen Startpunkt, dann führe den Cursor, um den Bogen den kurzen oder langen Weg herum zu schwenken, und klicke, um ihn festzulegen. Es spiegelt das Bogen-Werkzeug für Kreise exakt.

## Eine Ellipse füllen

Eine geschlossene Ellipse ist ein vollwertiges **füllbares** Objekt, genau wie ein Kreis: wähle sie aus und nutze das Werkzeug **Region**, oder klicke mit dem Werkzeug **Füllung** in sie hinein, und Locus füllt die Kurve an Ort und Stelle — keine Regionsschleife nötig. Die Füllung erscheint im Stilstreifen der Ebenen und exportiert nach SVG. Siehe [Einen Kreis oder eine Ellipse füllen](circles-arcs#filling-a-circle-or-ellipse).

## Exaktes Rendering und Schnittpunkte

Ellipsen werden auf dem Bildschirm als echte Ellipsen gezeichnet, nicht als Ketten winziger gerader Kanten. Auch Kreuzungen sind exakt: wo eine **Linie, ein Strahl oder ein Segment** auf eine Ellipse oder einen elliptischen Bogen trifft, berechnet Locus die präzisen Schnittpunkte, und der Schwenkbereich des Bogens wird respektiert — eine Kreuzung außerhalb des gezeichneten Bogens bindet korrekt nicht.

> [!CAUTION]
> **Gegen den Build prüfen**
> Ein paar Grenzen sind zu beachten. Wo eine Ellipse auf einen **Kreis, Bogen oder eine andere Ellipse** trifft, wird die Kreuzung mit sehr hoher Präzision gelöst, aber über ein numerisches Verfahren statt eine geschlossene Form. Und Ellipsen sind noch nicht Teil der Flutfüll-Anordnung, sodass du eine Region nicht gegen eine Ellipsen-Grenze flutfüllen kannst. Prüfe das gegen deine Version, wenn ein Entwurf sich darauf stützt.

## Verwandt

- **Im Knotengraphen:** [Ellipse](node-ellipse) · [Elliptischer Bogen](node-elliptical-arc) — dieselben Ellipsen als Knoten bauen.
