<!-- breadcrumb -->
[Home](Home) › Einschränken mit Umschalt

‹ Zurück: [Rechtecke & Quadrate](rectangles) | Weiter: [Objekte auswählen](selection) ›

# Modellieren — Zeichnen

<!-- /breadcrumb -->

# Beim Erstellen mit Umschalt einschränken

*Umschalt beim Platzieren eines Punktes gedrückt zu halten fixiert ihn auf eine Achse oder erzwingt ein echtes Quadrat, mit einer gepunkteten Hilfslinie, die die Fixierung zeigt.*

Wenn du Punkte platzierst, um eine Form zu bauen, willst du oft, dass der nächste Punkt sauber landet — genau quer, genau hoch, oder in einem klaren rechten Winkel vom letzten. **Umschalt** beim Platzieren dieses Punktes gedrückt zu halten tut genau das: es lässt den Punkt in eine eingeschränkte Position einrasten, statt ihn dorthin fallen zu lassen, wo der Cursor gerade ist.

## Was Umschalt fixiert

Die Einschränkung ist immer **relativ zum vorherigen ausstehenden Punkt** — dem letzten Punkt, den du in der Form gesetzt hast, die du gerade zeichnest. Umschalt misst von dort aus, nicht vom Ursprung oder dem Raster als Ganzem.

Bei den meisten Werkzeugen fixiert das Gedrückthalten von Umschalt den neuen Punkt auf eine **Achse** relativ zu diesem vorherigen Punkt. Locus schaut, wie weit du dich horizontal gegenüber vertikal bewegt hast, und behält nur die größere Richtung, wobei die kleinere auf null gesetzt wird — sodass der Punkt auf einer klaren horizontalen oder vertikalen Linie von dort landet, wo du angefangen hast. Das ist die Platzierungs-Version der Achsenfixierung, die du beim Ziehen eines bestehenden Punktes mit gedrücktem Umschalt bekommst.

Das **XY-ausgerichtete Rechteck** ist der Sonderfall. Umschalt beim Platzieren seiner zweiten Ecke gedrückt zu halten erzwingt ein **echtes Quadrat** — es macht Breite und Höhe gleich (behält dabei die Richtung bei, in die du gezogen hast), sodass du von der ersten Ecke aus ein perfektes Quadrat bekommst, ohne das Werkzeug zu wechseln. Das ist dasselbe Quadrat, das du sonst mit dem dedizierten Quadrat-Werkzeug bauen würdest.

## Die gepunktete Hilfslinie

Während die Einschränkung aktiv ist, zeichnet Locus eine sanfte **gepunktete Hilfslinie** vom Ankerpunkt durch deine fixierte Cursorposition. Sie ist da, damit du die Fixierung sehen kannst, während sie passiert — und siehst, *welche* Achse sie erwischt hat — bevor du den Klick festlegst. Die Gummiband-Vorschau der Form folgt derselben Einschränkung, sodass das, was du beim Schweben siehst, das ist, was du beim Loslassen bekommst.

## Welche Werkzeuge es betrifft

Die Umschalt-eingeschränkte Platzierung gilt für die Mehrklick-Werkzeuge, die einen **freien Punkt bei einem späteren Klick** ablegen — die, bei denen der nächste Punkt überallhin gehen könnte und eine Fixierung sinnvoll ist. Dazu gehören Segmente, Linien durch Punkte, Strahlen, Kreise, Drei-Punkt-Kreise, Bögen, Ellipsen und elliptische Bögen, das ausgerichtete Rechteck (als Quadrat), Quadrate, Mittelpunkte, Teilen, Mittelsenkrechte und die Winkelhalbierende in ihrem Punktmodus.

Das einfache Werkzeug **Punkt** beachtet Umschalt ebenfalls, aber relativ zum **aktuell ausgewählten Punkt** statt zu einem ausstehenden: mit einem ausgewählten Punkt hältst du Umschalt, während du den nächsten Punkt fallen lässt, und er wird achsenfixiert auf diese Auswahl — dieselbe gepunktete Hilfslinie, über das Fadenkreuz gezeichnet.

Das **gerichtete Rechteck** ist ein Teilfall: Umschalt fixiert nur seine **zweite Ecke**. Sein dritter Klick legt die Breite des Rechtecks fest — ein senkrechter Abstand —, der absichtlich frei bleibt, damit du ihn beliebig dimensionieren kannst.

> [!NOTE]
> Werkzeuge, die keinen freien Punkt relativ zu einem anderen platzieren — Auswählen, Gleiter, der Radiuswert-Kreis, Senkrechte, Parallele, Tangente und Schnittpunkt — reagieren nicht auf Umschalt. Es gibt nichts, was die Einschränkung fixieren könnte, also tut das Gedrückthalten von Umschalt bei ihnen einfach nichts.

Für den verwandten Quadrat-Shortcut und die Werkzeuge, mit denen er verbunden ist, siehe [Rechtecke & Quadrate](rectangles).
