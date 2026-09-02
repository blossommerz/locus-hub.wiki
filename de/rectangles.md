<!-- breadcrumb -->
[Home](Home) › Rechtecke & Quadrate

‹ Zurück: [Zirkel & Lineal](compass-straightedge) | Weiter: [Einschränken mit Shift](constrain) ›

# Modellieren — Zeichnen

<!-- /breadcrumb -->

# Rechtecke & Quadrate

*Rechtecke und Quadrate in Locus bauen, und wie jedes Werkzeug seine Punkte platziert.*

<p align="center"><a href="../images/de/diagrams/rectangle-methods.png"><img src="../images/de/diagrams/rectangle-methods.png" width="100%" alt="Drei Platzierungsmethoden, nummeriert nach Klickreihenfolge. Rechteck: XY-ausgerichtet — klicke zwei gegenüberliegende Ecken (1, 2); bleibt achsenausgerichtet. Rechteck: Gerichtet — klicke zwei benachbarte Ecken (1, 2), um eine geneigte Kante festzulegen, dann legt ein dritter Klick die Breite fest. Quadrat — klicke zwei benachbarte Ecken (1, 2); die gleiche Seite wird automatisch bei 90° gesperrt, gezeigt durch eine Rechtwinkel-Markierung und gleich lange Markierstriche."></a></p>

Locus gibt dir ein paar Möglichkeiten, vierseitige Formen abzulegen, jede geeignet für eine andere Art, über die gewünschte Form nachzudenken. Diese Seite behandelt die Rechteck- und Quadrat-Werkzeuge.

## Rechtecke

Es gibt zwei Rechteck-Werkzeuge, und der Unterschied liegt darin, welche Ecken du klickst.

Das **XY-ausgerichtete Rechteck** bleibt quadratisch zu den horizontalen und vertikalen Achsen. Du platzierst es, indem du **zwei gegenüberliegende Ecken** klickst — eine Ecke und die Ecke diagonal gegenüber. Was auch immer du ziehst, die Seiten bleiben am Raster ausgerichtet.

Das **gerichtete Rechteck** kann in jedem Winkel sitzen. Du platzierst es, indem du **zwei benachbarte Ecken** klickst — diese erste Kante legt sowohl die Länge als auch die Neigung des Rechtecks fest — und dann die Breite der gegenüberliegenden Seite festlegst. Du kannst diese Breite auf zwei Arten festlegen: durch Klicken eines **Durchgangspunkts**, durch den die ferne Kante verlaufen soll, oder durch direktes Eintippen eines **Breitenwerts**. Das ist das Werkzeug, zu dem du greifst, wenn du ein Rechteck willst, das vom Raster weg gedreht ist.

## Quadrate

Das Werkzeug **Quadrat** funktioniert wie die ersten beiden Klicks des gerichteten Rechtecks, aber die Form ist quadratisch gesperrt. Du klickst **zwei benachbarte Ecken**, um eine Seite festzulegen, und die andere Seite wird um feste 90° dazu gedreht — sodass die Breite immer automatisch der Seitenlänge entspricht. Kein dritter Klick nötig.

> [!TIP]
> Du kannst auch ein echtes Quadrat direkt vom XY-ausgerichteten Rechteck bekommen, indem du **Shift** hältst, während du die zweite Ecke platzierst — das erzwingt gleiche Breite und Höhe. Siehe [Erstellung mit Shift einschränken](constrain).

## Rechtecke und Quadrate sind Umrisse, keine Füllungen

Rechtecke und Quadrate zeichnen sich als **Umriss-Gruppe**, nicht als gefüllter Farbblock. Jedes ist ein ordentliches Bündel seiner vier Eckpunkte und vier Begrenzungssegmente, zusammengehalten als Gruppe. Das passt zu Locus' Ansatz „Kurven zeichnen, bei Bedarf füllen" — du bekommst editierbare Umrissgeometrie, die du später bei Bedarf füllen kannst, statt dir von Anfang an eine feste Region aufzuzwingen.

Weil die Ecken echte Punkte sind, kannst du jede Ecke ziehen, um die Größe zu ändern, und die Form bleibt dabei ein echtes Rechteck. Das Löschen des Rechtecks entfernt seine ganze Gruppe sauber. Ein Rechteck mit null Breite oder Höhe wird abgelehnt, sodass du nicht versehentlich ein flaches erzeugen kannst.

## Verwandte Themen

- **Im Knotengraphen:** [Rechteck: XY-ausgerichtet](node-rectangle-xy-aligned) · [Rechteck: Gerichtet](node-rectangle-directed) · [Quadrat](node-square) — dieselben Rechtecke als Knoten bauen.
