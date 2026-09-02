<!-- breadcrumb -->
[Home](Home) › Linien, Strahlen & Segmente

‹ Vorheriges Thema: [Koordinaten eingeben](coordinate-entry) | Nächstes Thema: [Kreise & Bögen](circles-arcs) ›

# Modellieren — Zeichnen

<!-- /breadcrumb -->

# Linien, Strahlen & Segmente

*Endliche Segmente, unendliche Linien und Strahlen als Halbgeraden, plus die darauf aufgebauten Konstruktionen — Parallelen, Senkrechte, Halbierende und Tangenten.*

Locus hält drei Geraden-Objekte streng auseinander, weil sie sich unterschiedlich verhalten, sobald du etwas mit ihnen schneidest.

## Segment, Linie und Strahl

<p align="center"><a href="../images/de/diagrams/line-kinds.png"><img src="../images/de/diagrams/line-kinds.png" width="100%" alt="Dieselben zwei definierenden Punkte A und B und dieselben drei kreuzenden Wände in jeder Zeile. Segment: nur die Wand zwischen A und B registriert eine Kreuzung (blauer Punkt); die Wände jenseits jedes Endes tun es nicht (graues ✕), und die volle Ausdehnung des Objekts wird gestrichelt gezeigt. Linie: unendlich in beide Richtungen, sodass alle drei Wände registrieren, mit Pfeilspitzen an beiden Enden. Strahl: nur vorwärts von A aus, sodass die Wand hinter dem Start nicht registriert, die davor liegenden aber schon."></a></p>

Ein **Segment** ist endlich — die Kante zwischen zwei Punkten, und nichts darüber hinaus. Eine **Linie** ist vollständig unendlich und läuft für immer in beide Richtungen. Ein **Strahl** ist eine Halbgerade: Er beginnt *an* einem Punkt und schießt unendlich durch einen zweiten.

Diese Unterscheidung ist nicht kosmetisch. Sie bestimmt, wo Kreuzungen zählen:

- Ein **Segment** kreuzt ein anderes Objekt nur **zwischen seinen beiden Endpunkten** — dort, wo es tatsächlich gezeichnet ist.
- Eine **Linie** kreuzt entlang ihrer ganzen unendlichen Ausdehnung.
- Ein **Strahl** kreuzt nur auf der **vorwärts** gerichteten Hälfte, vor seinem Startpunkt, nie dahinter.

Willst du also, dass zwei kurze Kanten eine Kreuzung jenseits ihrer Enden registrieren, baue stattdessen eine **Linie** durch diese Punkte statt eines Segments. Alle drei tragen bearbeitbare definierende Punkte, sodass du ihre Enden später neu zuweisen kannst und alles, was darauf aufbaut, live aktualisiert wird.

## Parallele und senkrechte Linien

<p align="center"><a href="../images/de/diagrams/line-constructions.png"><img src="../images/de/diagrams/line-constructions.png" width="100%" alt="Fünf Linienkonstruktionen. Parallele: eine konstruierte Linie durch einen äußeren Punkt P, parallel zu einer Basislinie verlaufend. Senkrechte: eine Linie, die von P im rechten Winkel auf die Basis fällt. Mittelsenkrechte: eine Linie durch den Mittelpunkt des Segments A–B im rechten Winkel, mit gleich langen Strichmarken auf beiden Hälften. Winkelhalbierende: eine Linie, die den Winkel am Scheitel V teilt, mit zwei gleich großen Teilwinkel-Bögen. Tangenten von einem Punkt: die zwei Tangentenlinien von P, die einen Kreis berühren. In jedem Fall ist die Eingangsgeometrie dunkel und die konstruierte Linie blau."></a></p>

Gib dem Parallelen-Werkzeug eine Basislinie (oder ein Segment) und einen Punkt, und es zeichnet die unendliche Linie durch diesen Punkt, die parallel zur Basis verläuft. Das Senkrechte-Werkzeug macht dasselbe im rechten Winkel zur Basis. Beide bleiben live — bewege die Basis oder den Punkt, und das Ergebnis richtet sich neu aus.

## Mittelsenkrechte

Die Mittelsenkrechte ist die Linie im rechten Winkel zu einem Segment durch dessen Mittelpunkt — die Menge der Punkte, die von beiden Enden gleich weit entfernt sind. Baue sie aus zwei Punkten oder aus einem einzelnen Segment.

Wie der Mittelpunkt ist sie eine **duale** Konstruktion: Sie kann entweder durch zwei lose Punkte oder durch ein Segment definiert werden, und du kannst später zwischen beiden umschalten, indem du ihre Referenzzeile doppelklickst und die andere Art wählst. Aus einem Segment gebaut, merkt sie sich dieses Segment und folgt seinen Endpunkten, wenn sie sich bewegen.

## Winkelhalbierende

Die Winkelhalbierende teilt den Winkel zwischen zwei Schenkeln. Jeder Schenkel kann ein **Punkt** oder ein **Objekt** (ein Segment, ein Strahl oder eine Linie) sein, und du kannst sie mischen:

- Zwei Punktschenkel halbieren den Winkel an einem gewählten Scheitel.
- Zwei Objektschenkel halbieren den Winkel dort, wo sich die beiden Objekte kreuzen — der Scheitel wird für dich gefunden.
- Eine Kombination aus beidem halbiert zwischen der Richtung des Punkts und der Richtung des Objekts am Scheitel.

Standardmäßig ist das Ergebnis eine unendliche Linie. Schalte **Nur Strahl** ein, und du erhältst stattdessen eine Halbgerade, die am Scheitel beginnt und entlang der Halbierungsrichtung hinausläuft — nützlich, wenn du die Halbierende nur in eine Richtung willst.

## Tangente an einen Kreis

Das Tangenten-Werkzeug zeichnet eine Linie von einem äußeren Punkt, die einen Kreis (oder Bogen) gerade berührt. Es gibt immer zwei solche Tangenten, eine auf jeder Seite. Beim Zeichnen klickst du den äußeren Punkt und dann den Kreis an, und Locus setzt einen **ziehbaren Tangentenpunkt** auf den Kreis — ziehe ihn, um zwischen den beiden Tangenten zu wechseln; er folgt deinem Cursor und rastet beim Loslassen am exakten Berührpunkt ein. Ein Punkt innerhalb des Kreises hat keine Tangente, solche werden übersprungen.

## Eine Linie zu einem Strahl umschalten

Jedes Linienobjekt trägt einen kleinen **LINIE / STRAHL**-Schalter in seiner Zeile im Ebenen-Bedienfeld. Klicke ihn an, um dieses Objekt zwischen dem Zeichnen als volle unendliche Linie und dem Zeichnen als Halbgerade von seinem Anker aus umzuschalten. Das ist das Bedienfeld-seitige Gegenstück zur Nur-Strahl-Option der Winkelhalbierenden — dieselbe objektbezogene Wahl, dargestellt als Kontrolle, die du jederzeit umlegen kannst.

> [!TIP]
> Wo diese Objekte Kreuzungen mit Kreisen und Ellipsen registrieren, siehe [Kreise & Bögen](circles-arcs) und [Ellipsen](ellipses).

## Siehe auch

- **Im Knotengraphen:** [Linie](node-line) · [Segment](node-segment) · [Strahl](node-ray) — baue dieselben Linien als Knoten.
