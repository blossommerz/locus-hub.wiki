<!-- breadcrumb -->
[Home](Home) › Datentyp-Referenz

‹ Zurück: [Menüreferenz](menus) | Weiter: [Glossar](glossary) ›

# Referenz

<!-- /breadcrumb -->

# Datentyp-Referenz

*Die Arten von Daten, die zwischen Knoten im Knotengraphen fließen, und was jede davon trägt.*

Jede Verbindung im Knotenfenster trägt eine bestimmte **Art** von Daten. Sockel sind nach Typ eingefärbt und geformt, sodass du auf einen Blick erkennst, was ein Knoten erwartet und was er erzeugt — und ob sich zwei Sockel verdrahten lassen.

## Die Typen

<p align="center"><a href="../images/de/diagrams/data-types-legend.png"><img src="../images/de/diagrams/data-types-legend.png" width="72%" alt="Die zehn Datentypen, jeweils mit ihrem Sockel-Symbol und ihrer Farbe: Zahl (traubenfarbener offener Ring), Punkt (blauer gefüllter Kreis), Kurve (grünes Dreieck), Region (oranges Quadrat), boolescher Wert (pinkes Rechtsdreieck), Farbe (gelbes Sechseck), Bild (cyanfarbenes Umriss-Quadrat), Zeichenkette (schiefergraues Fünfeck), Auslöser (violette hohle Raute), Any (neutraler gefüllter Punkt, gleiche Größe wie Punkt)"></a></p>

*Jeder Typ hat seine eigene Farbe und Sockel-Form — dieselbe Paarung überall, wo Sockel, Kabel und Legenden auftauchen.*

| Typ | Sieht aus wie | Was er trägt |
|---|---|---|
| **Zahl** | traubenfarbener offener Ring | Eine einzelne Zahl — eine Anzahl, ein Abstand, ein Radius, ein Winkel |
| **Punkt** | blauer gefüllter Kreis | Ein oder mehrere Punkte im Raum |
| **Kurve** | grünes Dreieck | Linien und Bögen — offene Pfade |
| **Region** | oranges Quadrat | Eine gefüllte, umschlossene Fläche |
| **boolescher Wert** | pinkes Rechtsdreieck | Ein An/Aus-Wert (wahr oder falsch) |
| **Farbe** | gelbes Sechseck | Eine Farbe, verwendet für Füllungen und Konturen |
| **Bild** | cyanfarbenes Umriss-Quadrat | Ein Rasterbild, abgetastet in ein Feld |
| **Zeichenkette** | schiefergraues Fünfeck | Text, etwa eine Maske oder eine Beschriftung |
| **Auslöser** | violette hohle Raute | Ein einmaliger Impuls (Ausführung) — drücke einen [Knopf](node-button) oder verdrahte einen hinein, um einen manuellen Knoten auszuführen |
| **Any** | nimmt den live Typ an | Ein flexibler Sockel, der annimmt, was auch immer hereinfließt |

## Über `Any`-Sockel

Ein **Any**-Sockel legt sich nicht auf einen einzelnen Typ fest. Wenn du etwas hineinverdrahtest, nimmt er die Farbe und Form des tatsächlich fließenden Werts an — sodass ein Any-Sockel, der eine Region trägt, grün zeigt, und einer, der Punkte trägt, blau.

Das ist der Grund, warum manche Sockel von Knoten scheinbar „die Farbe wechseln", während du sie verbindest: sie spiegeln den live fließenden Typ wider, nicht was sie sind, ändert sich. Ein Any-Sockel akzeptiert weiterhin alles, egal was gerade fließt.

> [!TIP]
> Ein **dickes Kabel** bedeutet, dass die Verbindung eine *Liste* mehrerer Elemente trägt statt eines einzelnen — zum Beispiel ein ganzes Array von Regionen statt einer einzigen. Es ist ein schneller visueller Hinweis, dass ein Knoten in viele Teile auffächert.

> [!NOTE]
> Punkte, Kurven und Regionen sind alle Formen von Geometrie — Punkte sind Orte, Kurven sind offene Pfade, und Regionen sind umschlossene Flächen, die du füllen kannst. Zahl, boolescher Wert, Zeichenkette und Farbe beschreiben oder stylen diese Geometrie, statt selbst Formen zu sein.

## Sockel beim Verdrahten abgleichen

<p align="center"><a href="../images/de/diagrams/data-types-matrix.png"><img src="../images/de/diagrams/data-types-matrix.png" width="86%" alt="Ein Zehn-mal-Zehn-Kompatibilitätsraster: Ausgangstypen links unten, Eingangstypen oben quer. Ein Häkchen markiert eine gültige Verbindung — die Diagonale (gleicher Typ zu gleichem Typ) plus die gesamte Any-Zeile und -Spalte, hervorgehoben als universell kompatibel; jede andere Zelle ist blockiert"></a></p>

Du kannst einen Ausgang mit einem Eingang verbinden, wann immer ihre Typen kompatibel sind. In der Praxis heißt das:

- Gleicher Typ zu gleichem Typ verbindet sich immer — ein Region-Ausgang in einen Region-Eingang, eine Zahl in eine Zahl.
- Ein **Any**-Sockel akzeptiert jeden Typ, ist also der flexibelste Verbindungspunkt.
- Ein konkreter Ausgang (sagen wir, eine Kurve) passt nicht in einen Sockel, der einen anderen konkreten Typ erwartet (sagen wir, eine Farbe).

Wenn sich ein Kabel nicht anschließen lässt, prüfe, ob Form und Farbe der beiden Sockel kompatibel sind — der visuelle Hinweis sagt dir, dass die Typen nicht zusammenpassen.

*Ausgänge (Zeilen) gegen Eingänge (Spalten): ein Häkchen bedeutet, sie verbinden sich. Gleicher Typ verbindet sich immer, und **Any** — die letzte Zeile und Spalte — überbrückt alles.*

> [!TIP]
> Wenn du unsicher bist, was ein Sockel trägt, fahre darüber, um seinen Namen zu lesen und seine Farbe zu beobachten. Ein bereits verdrahteter Any-Sockel zeigt dir den live durch ihn fließenden Typ, was oft der schnellste Weg ist, einen Knotengraphen zu verstehen, den du nicht selbst gebaut hast.
