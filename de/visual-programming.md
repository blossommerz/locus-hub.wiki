<!-- breadcrumb -->
[Home](Home) › Grundlagen der visuellen Programmierung

‹ Zurück: [Fenster](menu-window) | Weiter: [Wie der Knotengraph funktioniert](overview) ›

# Das Knotenfenster

<!-- /breadcrumb -->

# Grundlagen der visuellen Programmierung

*Neu bei Knotengraphen? Fang hier an — was visuelle Programmierung ist, und warum Locus sie für Musterdesign benutzt.*

Die eine Hälfte von Locus ist ein **Knotengraph**: ein Arbeitsbereich, in dem du ein Design baust, indem du kleine Kästen mit Kabeln verbindest, statt Code zu schreiben. Wenn du noch nie einen benutzt hast, ist diese Seite die sanfte Einführung. Nichts hier setzt voraus, dass du programmieren kannst.

## Die Idee in einem Satz

**Du erzeugst ein Ergebnis, indem du kleine Schritte zusammenverdrahtest** — jeder Kasten erledigt eine Aufgabe, und ein Kabel trägt das Ergebnis eines Kastens in den nächsten.

Das ist alles. Es gibt keinen Code zu tippen und keine Syntax zu merken. Du platzierst die Teile, die du willst, und zeichnest Verbindungen zwischen ihnen, und die fertige Kette *ist* dein Programm.

## Knoten, Kabel und Fluss

<p align="center"><a href="../images/de/diagrams/visual-programming-graph.png"><img src="../images/de/diagrams/visual-programming-graph.png" width="100%" alt="Ein kleiner Knotengraph, von links nach rechts gelesen: ein auf 5 gesetzter Repeat-Schieberegler speist die Eingänge Anzahl X und Anzahl Y eines Muster-Knotens; ein Quadrat speist den Geometrie-Eingang von Muster; Muster gibt an eine Pattern-Vorschau aus"></a></p>

Drei Wörter decken fast alles ab:

- Ein **Knoten** ist ein Kasten, der eine Aufgabe erledigt — eine Zahl erzeugen, einen Kreis zeichnen, eine Form drehen, Dinge in eine Liste sammeln. Er hat **Eingänge** auf seiner linken und **Ausgänge** auf seiner rechten Seite.
- Ein **Kabel** trägt einen Wert vom Ausgang eines Knotens in den Eingang eines anderen. Daten fließen **von links nach rechts**, von den Quellen, die du einrichtest, hin zum fertigen Ergebnis.
- Die ganze Anordnung ist ein **Knotengraph** — dein Rezept. Er liest sich wie ein kleines Fließband: Rohwerte kommen links herein, und jeder Knoten auf dem Weg verwandelt sie, bis die fertige Geometrie rechts herauskommt.

Weil der Fluss immer nur vorwärts geht — nichts schleift sich zurück — kannst du ein Design immer lesen, indem du es von seinen Quellen hin zu seinem Ergebnis verfolgst.

*Ein ganzes Design in vier Kästen, von links nach rechts gelesen: Der **Repeat**-Schieberegler legt fest, wie viele Kopien, das **Quadrat** ist das Motiv, **Muster** wiederholt es zu einem Raster, und **Pattern** zeigt das Ergebnis. Ändere den Schieberegler, und das Raster zeichnet sich neu.*

## Es aktualisiert sich live

Der Knotengraph **läuft immer**. Es gibt keinen „Ausführen"-Knopf und kein Warten: Ändere irgendwo einen Wert, und alles, was davon abhängt, berechnet sich sofort neu. Ziehe einen Schieberegler, und das Muster, das er steuert, zeichnet sich neu, während du zusiehst.

> [!TIP]
> Wenn du eine **Tabellenkalkulation** benutzt hast, kennst du die Kernidee schon. Eine Zelle, die andere Zellen addiert, aktualisiert sich in dem Moment, in dem du eine davon änderst — du bearbeitest die *Eingänge*, und die Ergebnisse folgen. Ein Knotengraph ist dasselbe Prinzip, gezeichnet als Kästen und Kabel statt als Raster.

## Warum Muster so gebaut werden

Musterdesign ist Wiederholung mit Variation, und genau darin ist ein Knotengraph gut. Verdrahte ein Motiv in einen Symmetrie-Knoten, und du bekommst das ganze sich wiederholende Feld; setze einen Schieberegler auf die Anzahl, und du kannst von vier Kopien auf vierhundert wählen, während du live zusiehst, wie es sich aktualisiert. Du beschreibst die *Regel*, und der Knotengraph erzeugt jede Instanz davon — sodass das Erkunden eines Designs zu einer Sache wird, ein paar Werte anzustoßen, statt irgendetwas neu zu zeichnen.

Das ist, warum Locus den Knotengraphen mit der Handzeichnen-Seite paart. Du **zeichnest** typischerweise **ein Motiv durch Konstruktion** und **wiederholst und variierst es dann im Knotengraphen** — das Zeichnen ist die reine Form, der Knotengraph ist die Maschine, die sie vervielfacht. Siehe [Kernkonzepte](core-concepts) dafür, wie die beiden Hälften zusammenpassen.

## Wo es als Nächstes weitergeht

- **[Wie der Knotengraph funktioniert](overview)** — Knoten, Sockel, Kabel und Live-Auswertung im Detail
- **[Sockel & Kabel](sockets-and-wires)** — wie Farbe und Dicke dir sagen, was ein Kabel trägt
- **[Knoten hinzufügen & verbinden](adding-nodes)** — Knoten schnell platzieren und verdrahten
- **[Dein erstes Muster](first-pattern)** — ein kurzer Rundgang von Anfang bis Ende
