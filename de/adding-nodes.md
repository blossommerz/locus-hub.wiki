<!-- breadcrumb -->
[Home](Home) › Knoten hinzufügen & verbinden

‹ Zurück: [Sockel & Kabel](sockets-and-wires) | Weiter: [Schieberegler & Zahleneingaben](sliders) ›

# Das Knotenfenster

<!-- /breadcrumb -->

# Knoten hinzufügen & verbinden

*Füge Knoten aus dem Menü oder der Befehlspalette hinzu und verdrahte sie schnell miteinander.*

Es gibt zwei Wege, einen Knoten zu platzieren, und eine Handvoll kleiner Kniffe, die das Verdrahten schnell machen, sobald der Knotengraph voll wird.

## Das Hinzufügen-Menü

Das Hinzufügen-Menü gruppiert Knoten in acht Kategorien, sodass verwandte Bausteine beieinander sitzen:

- **Eingabe** — Wertquellen (Schieberegler, Zahlen, Schalter, Zufall)
- **Daten** — Listen- und Sammlungswerkzeuge
- **Punkt** — Positionen und Punktarbeit
- **Kurve** — Linien und Konturen
- **Region** — gefüllte Flächen
- **Transformieren** — Verschieben, Drehen, Skalieren, Spiegeln
- **Cluster** — die Eingangs- und Ausgangsknoten zum Bau wiederverwendbarer Cluster
- **Brücke** — die Knoten, die Geometrie in den Knotengraphen hinein- und wieder herausbewegen

Durchsuche eine Kategorie, wenn du ungefähr weißt, was für ein Ding du willst, aber nicht seinen genauen Namen.

## Die Befehlspalette

Für Tempo: öffne die Befehlspalette und fang an zu tippen. Sie durchsucht **alles** — jeden Knoten und Befehl — und zeigt neben jedem Ergebnis eine kurze Beschreibung, damit du ähnliche Knoten unterscheiden kannst, bevor du einen platzierst. Die Palette **lernt auch deine Reihenfolge**: die Knoten, nach denen du am häufigsten greifst, steigen mit der Zeit nach oben, sodass deine üblichen Auswahlen zuerst erscheinen.

> [!TIP]
> Drei kommagetrennte Zahlen in die Palette zu tippen erzeugt einen Schieberegler statt einer Suche. Siehe [Schieberegler & Zahleneingaben](sliders).

> [!TIP]
> **Schnelleingabe für Wertquellen.** Tippe eine bloße Zahl und drücke Enter, um einen **Zahl**-Knoten mit diesem Wert abzulegen. Du kannst auch eine **benannte Konstante** eingeben — sie werden unscharf abgeglichen, sodass wenige Buchstaben genügen — um eine Zahl mit diesem Wert abzulegen:
>
> - **Mathematik:** `pi`, `tau`, `e`, `phi`, `sqrt 2` / `sqrt 3` / `sqrt 5`, `silver` und `goldenAngle` (137,5°, in denselben Grad, die Drehen verwendet).
> - **Einheitenumrechnungen:** weil [Knotenzahlen immer in Millimetern](preferences#the-node-graph-is-always-millimeters) sind, rechnen diese Konstanten in deine Arbeitseinheit um und zurück. `intomm` (25,4) und `mmtoin`, plus `fttomm` / `mmtoft` und `mtomm` / `mmtom` — sowie die **Flächen**-Varianten `sqintosqmm` / `sqmmtosqin` (und die Fuß-/Meter-Entsprechungen). Multipliziere mit eins, um einen Wert über Einheiten hinweg zu übertragen: ein Rechnen-Knoten mit `Wert × mmtoin` liest eine mm-Länge in Zoll aus, `Fläche × sqmmtosqin` verwandelt mm² in in². Neue Einheiten, die zur App hinzugefügt werden, erhalten ihre vier Konstanten automatisch.
>
> Die vollständige Liste mit durchgerechneten Beispielen findest du auf der Seite [Konstanten & Einheitenumrechnungen](constants).

## Knoten verbinden

Um zwei Knoten zu verdrahten, ziehe von einem **Ausgangs**-Sockel zu einem **Eingangs**-Sockel. Die Verbindung greift nur, wenn die beiden Enden kompatible Typen haben — ein passender Typ oder ein *Any*-Sockel, der alles akzeptiert.

### Einen Knoten auf ein Kabel fallen lassen

Du musst nicht trennen und neu verbinden, um mittendrin einen Knoten einzufügen. Ziehe einen Knoten über ein bestehendes Kabel, und falls er einen kompatiblen Ein- und Ausgang für das hat, was dieses Kabel trägt, leuchtet das Kabel mit einem gestrichelten Heiligenschein auf, um die Einfügung zu zeigen. Lass ihn dort fallen, und Locus verdrahtet die Verbindung so um, dass sie **durch** deinen neuen Knoten läuft — die ursprüngliche Verbindung wird durch zwei ersetzt, eine in den Knoten hinein und eine aus ihm heraus.

Das ist der schnelle Weg, um ein Drehen oder einen Stil mitten in eine fertige Kette einzufügen.

## Kleine Zeitsparer

- **Tab** übernimmt das gerade bearbeitete Feld und springt zum **nächsten bearbeitbaren Wert** am Knoten, dessen Text vorausgewählt ist. Umschalt+Tab springt zurück. Ein Knoten mit mehreren Feldern — etwa X und Y eines Punktes — lässt sich ohne Maus ausfüllen.
- **Doppelklicke die Kopfzeile eines Knotens**, um ihn umzubenennen. Dein eigener Name sitzt links; der zugrunde liegende Typ des Knotens bleibt rechts in kleinerer, hellerer Schrift, sodass du nie den Überblick verlierst, was es ist. Lösche den Namen, um zum Standardnamen zurückzukehren.
- **Rechtsklick auf einen Knoten ▸ Hilfe** öffnet die Wiki-Seite dieses Knotens im integrierten Doku-Betrachter — der schnellste Weg von einem Knoten zu seiner Referenz.

> [!NOTE]
> Das Umbenennen eines Knotens ist nur eine Beschriftung — es ändert nichts daran, was der Knoten tut oder wie er verbunden ist.
