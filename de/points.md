<!-- breadcrumb -->
[Home](Home) › Punkte

‹ Zurück: [Grundlagen der Leinwand](canvas) | Weiter: [Koordinaten eingeben](coordinate-entry) ›

# Modellieren — Zeichnen

<!-- /breadcrumb -->

# Punkte

*Freie Punkte, Gleiter auf Objekten, Schnittpunkte, Mittelpunkte, Spannen teilen und mit den Pfeiltasten bewegen.*

<p align="center"><a href="../images/de/diagrams/points-kinds.png"><img src="../images/de/diagrams/points-kinds.png" width="100%" alt="Fünf Punktarten nebeneinander: ein freier Punkt mit vier Zieh-Pfeilen; ein Gleiter auf einem Kreis mit einem grünen Bewegungsbogen, der der Kurve folgt; ein Schnittpunkt, wo sich zwei Linien kreuzen, markiert mit einem Fadenkreuz; ein Mittelpunkt zwischen den Punkten A und B; und eine Spanne von A nach B, geteilt in vier gleiche Teile durch drei innere Punkte. Definierende Punkte sind dunkel gezeichnet; berechnete Punkte (Schnittpunkt, Mittelpunkt, Teilung) sind blau."></a></p>

Punkte sind die Anker, auf denen alles andere aufgebaut ist. Locus führt mehrere Punktarten, und der Unterschied zwischen ihnen liegt darin, *wie jeder positioniert wird* — manche ziehst du frei, manche sind an eine Kurve gepinnt, manche werden aus anderen Objekten berechnet und aktualisieren sich von selbst.

## Freie Punkte

Ein freier Punkt ist einer, den du überall platzierst und nach Belieben ziehst. Er ist der grundlegendste Baustein und verhält sich wie ein Parameter deines Designs: bewege ihn, und alles, was darauf aufgebaut ist, folgt.

Klappe die Zeile eines freien Punktes im Ebenen-Bedienfeld auf, und du findest editierbare **X**- und **Y**-Felder. Tippe eine Zahl, um eine Koordinate exakt festzulegen. Diese Felder akzeptieren auch einfache `+`- und `−`-Ausdrücke, sodass du etwas wie `12 + 5` zum Addieren tippen kannst, oder mit einem Minus beginnst, um zu subtrahieren — praktisch, um eine Koordinate um einen bekannten Betrag zu verschieben, ohne die Rechnung selbst zu machen. Änderungen werden mit Enter bestätigt und sind ein einzelner Rückgängig-Schritt.

> [!TIP]
> Um einen Punkt in **einem** Schritt exakt an Koordinaten zu **platzieren** — statt ihn abzulegen und danach zu bearbeiten — tippe die Koordinaten direkt in die Befehlspalette. Siehe [Koordinaten eingeben](coordinate-entry).

> [!NOTE]
> Nur von Hand erstellte freie Punkte sind auf diese Weise editierbar. Punkte, die ein Knoten erzeugt hat, oder die abgeleitet sind (Gleiter, Schnittpunkte, Mittelpunkte), zeigen ihre Koordinaten schreibgeschützt — sie werden von ihren übergeordneten Objekten gesteuert, also änderst du sie, indem du das änderst, was sie definiert.

### Auswählen unter gestapelten Punkten

Wenn zwei oder mehr echte, anklickbare Punkte auf derselben Stelle landen — etwa ein von Hand platzierter Punkt, der genau auf einem realisierten Knotenpunkt sitzt —, greift ein Klick dort mit dem Werkzeug Punkt nicht stillschweigend nach dem, der zufällig obenauf liegt. Eine kleine Auswahlliste erscheint mit jedem Kandidaten, sodass du genau den auswählst, den du meinst — dieselbe Unterscheidungsliste, die auch anderswo für eine überlappende Auswahl verwendet wird (siehe [Sich auf der Zeichenfläche bewegen](canvas#selecting-objects)). Ein einzelner Punkt, eine bloße Kreuzung oder leerer Raum sind davon nicht betroffen — die Auswahlliste erscheint erst, wenn es einen echten Stapel zur Auswahl gibt.

## Punkte auf einem Objekt (Gleiter)

Lass einen Punkt auf ein Segment, einen Strahl, eine Linie, einen Kreis, einen Bogen oder eine Ellipse fallen, und er bindet sich an diese Kurve — frei, **entlang** ihr zu gleiten, aber nie davon herunter. Diese werden oft Gleiter genannt. Wenn du einen ziehst, bleibt er auf sein Wirtsobjekt projiziert; auf einem Bogen oder elliptischen Bogen klemmt er auf den Schwenkbereich fest, und auf einem vollen Kreis oder einer Ellipse wickelt er sich herum.

Du kannst absichtlich einen mit dem Werkzeug „Auf Objekt“ erstellen, oder einfach einen Punkt beim Zeichnen auf eine Kurve fallen lassen — der grüne Ring-Einrast-Hinweis (siehe [den Leinwand-Leitfaden](canvas)) sagt dir, dass die Bindung erfolgen wird.

## Schnittpunkte

Klicke, wo sich zwei Objekte kreuzen, und Locus erzeugt einen Schnittpunkt, der an **beide** gebunden ist. Er berechnet sich in jedem Frame neu, sodass er der Kreuzung folgt, wenn sich eines der Objekte bewegt — ziehe den Radius eines Kreises, und der Schnittpunkt verfolgt die Bewegung. Das funktioniert über jede Kombination aus Segmenten, Linien, Strahlen, Kreisen und Bögen.

Ein Schnittpunkt merkt sich seine beiden Quellobjekte, und du kannst jedes davon im Ebenen-Bedienfeld austauschen: Der Punkt setzt sich selbst auf die nächste Kreuzung des neuen Paares neu.

## Mittelpunkte

Das Mittelpunkt-Werkzeug legt einen Punkt genau auf halbem Weg zwischen zwei Punkten ab und verfolgt beide, während sie sich bewegen. Es gibt auch eine **Einzelsegment-Form**: Klicke ein einzelnes Segment an, und du bekommst direkt seinen Mittelpunkt, ohne die beiden Endpunkte einzeln auszuwählen.

Der Mittelpunkt ist eine **zweiformige** Konstruktion — er kann entweder durch zwei lose Punkte *oder* durch ein Segment definiert werden, und du kannst ihn später zwischen den beiden umdefinieren. Doppelklicke seine Referenzzeile und wähle ein Segment, um ihn auf segmentdefiniert umzustellen, oder wähle Punkte, um ihn zurückzuwechseln. (Die Mittelsenkrechte funktioniert genauso — siehe [Linien, Strahlen & Segmente](lines).)

## Teilen: n gleiche Teile

Teilen ist der große Bruder des Mittelpunkts. Wähle zwei Punkte — oder ein einzelnes Segment — dann gib eine Teileanzahl ein, und Locus legt die inneren Punkte ab, die die Spanne in ebenso viele gleiche Stücke teilen. Fordere vier Teile an, und du bekommst die drei Punkte zwischen den Enden. Mit einer Anzahl von zwei gibt dir Teilen genau den einen Mittelpunkt, sodass es eine saubere Verallgemeinerung derselben Idee ist.

## Mit den Pfeiltasten bewegen

<p align="center"><a href="../images/de/diagrams/points-nudge.png"><img src="../images/de/diagrams/points-nudge.png" width="100%" alt="Bewegen mit den Pfeiltasten. Ein freier Punkt bewegt sich in freiem X und Y — die vier Pfeiltasten schieben ihn nach oben, unten, links oder rechts. Ein Gleiter bewegt sich stattdessen entlang seines Wirtsobjekts: der Tastendruck treibt ihn entlang der Kurve, der Tangente folgend, statt in freiem X/Y."></a></p>

Wenn der Modellierbereich fokussiert ist (und du nicht in ein Feld tippst), bewegen die Pfeiltasten den ausgewählten Punkt um einen kleinen Schritt. Nach oben bewegt ihn nach oben, und die vier Tasten entsprechen den offensichtlichen Richtungen. Halte Shift, um den zehnfachen Weg für einen groben Sprung zurückzulegen, oder Option für ein Zehntel des Schritts für Feinabstimmung. Mehrere ausgewählte Punkte gleichzeitig zu bewegen ist ein einzelner Rückgängig-Schritt.

Die Schrittgröße wird in den Einstellungen festgelegt und in deiner aktuellen Arbeitseinheit ausgedrückt, sodass der Standard ein Zehntel Millimeter ist und sich sinnvoll anpasst, wenn du die Einheit wechselst.

Gleiter bewegen sich auch, aber **entlang ihres Wirtsobjekts** statt in freiem X/Y. Der Pfeil, den du drückst, treibt den Punkt in welche Richtung auch immer entlang der Kurve verläuft — auf einer flachen Kurve bewegen ihn also die Links/Rechts-Tasten, und auf einer steilen die Auf/Ab-Tasten. Eine Taste, die quer zur Kurve gedrückt wird, bewegt den Punkt trotzdem, statt nichts zu tun. Wenn ein Gleiter in das festgeklemmte Ende seines Wirtsobjekts bewegt wird, tut der Tastendruck einfach nichts (kein verschwendeter Rückgängig-Schritt).

> [!NOTE]
> Das Bewegen mit den Pfeiltasten gilt für freie Punkte und Gleiter. Berechnete Punkte — Schnittpunkte, Mittelpunkte, Teilungspunkte — und gesperrte Punkte werden nicht bewegt, weil ihre Position von ihren übergeordneten Objekten kommt.

## Automatisches Ausblenden

Schalte **Punkte automatisch ausblenden** in den [Einstellungen](preferences#auto-hide-points) ein, und die Gerüstpunkte, die eine Konstruktion hinterlässt, räumen sich in dem Moment weg, in dem sie fertig ist — an Ort und Stelle ausgeblendet, nicht gelöscht, und über ihren eigenen Auge-Schalter im Ebenen-Bedienfeld immer wieder erreichbar.

Das schließt einen **Mittelpunkt oder Schnittpunkt ein, der für sich allein erstellt wurde**, ohne dass sonst etwas daneben gebaut wurde — sie sind Konstruktionshilfen im Dienst der Zeichnung, nicht die Zeichnung selbst, also blendet die Einstellung sie genauso aus, wie sie einen Punkt ausblendet, der beim Zeichnen einer Kurve übrig bleibt. Die eine Punktart, die automatisches Ausblenden in jedem Fall in Ruhe lässt, ist ein bloßer **freier Punkt**, der mit dem Werkzeug Punkt abgelegt wurde — da das Platzieren eines freien Punktes die ganze Aktion *ist*, gibt es nichts wegzuräumen. Teilungspunkte und Punkte, die du schon vor der Operation hattest, werden in keinem Fall angetastet.

## Verwandte Themen

- **Im Knotengraphen:** [Punkt](node-point) — denselben Punkt als Knoten aufbauen.
