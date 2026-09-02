<!-- breadcrumb -->
[Home](Home) › Listen & Sammlungen

‹ Vorheriges Thema: [Den Knotengraphen aufgeräumt halten](organizing) | Nächstes Thema: [Konstanten & Einheitenumrechnung](constants) ›

# Das Knotenfenster

<!-- /breadcrumb -->

# Listen & Sammlungen

*Wie der Knotengraph Listen trägt, und die Knoten, die sie sammeln, zählen und indizieren.*

Kabel tragen nicht nur einzelne Dinge — sie tragen **Listen**. Eine Liste kann eine Menge von Punkten, ein Bündel von Kurven oder eine Gruppe von Kacheln sein. Zu verstehen, wie Listen durch den Knotengraphen fließen, ist das, was ein kleines Rezept ein ganzes Muster erzeugen lässt.

## Eine Operation, eine ganze Liste

<p align="center"><a href="../images/de/diagrams/lists-collect-trio.png"><img src="../images/de/diagrams/lists-collect-trio.png" width="100%" alt="Drei Formen, verdrahtet mit den Eingängen Element, Element 2 und Element 3 eines Sammeln-Knotens; der Liste-Ausgang von Sammeln speist einen Element-bei-Index-Knoten (Index 1, gibt ein Element zurück) und einen Listenlänge-Knoten (gibt eine Anzahl zurück)"></a></p>

Wenn eine Liste in einen Knoten fließt, wendet der Knoten sich auf **jedes Element darin** an. Drehe eine Liste von Kacheln, und jede Kachel dreht sich; versetze eine Liste von Regionen, und jede Region wird versetzt. Du schleifst oder wiederholst nichts von Hand — die Operation einmal zu platzieren reicht, weil die Liste hindurchfließt.

Der visuelle Hinweis ist das **dicke Kabel**: Immer wenn eine Verbindung mehr als ein Element trägt, wird sie dick gezeichnet, sodass du auf einen Blick siehst, wo eine Liste unterwegs ist. Siehe [Wie der Knotengraph funktioniert](overview) für die Grundlagen zu Sockeln und Kabeln.

*Die drei Listenknoten zusammen: **Sammeln** bündelt getrennte Zuflüsse in eine Liste, dann zieht **Element bei Index** ein Element wieder heraus, und **Listenlänge** zählt sie.*

## Listenbewusste Knoten

Eine Liste reist auf einem **dicken Kabel**. Viele Knoteneingänge sind inzwischen **listenbewusst**: Statt einen einzelnen Wert zu nehmen, bilden sie über eine Liste ab und laufen einmal für jedes Element darin.

<img src="../images/icons/node-series.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Reihe](node-series)** ist die Quelle einer nackten Zahlenliste — eine Folge von Zahlen auf einem Kabel. **[Rechnen](node-math)** bildet seine Operation über eine Liste ab: eine Liste gegen einen Skalar **broadcastet** — der einzelne Wert gilt für jedes Element — während sich zwei Listen **index-für-index paaren**, Element 0 auf Element 0, Element 1 auf Element 1 und so weiter, bis zur Länge der kürzeren Liste.

Die elementweisen Eingänge über die Transformationen und Formen hinweg sind ebenfalls listenbewusst. Der Betrag von Drehen, Skalieren und Versatz; Rotation, Skalieren und Index von Platzieren und PlatzierenVariante; der Radius von **[Kreis: Zentrum + Radius](node-circle-center-radius)**; die Breite von **[Rechteck: Gerichtet](node-rectangle-directed)** — jeder akzeptiert nun eine **Liste** genauso bereitwillig wie eine einzelne Zahl oder ein Feld. Speise eine Liste von Radien in einen Kreis, und du bekommst einen Kreis pro Radius; speise eine Liste von Winkeln in eine Drehung, und jede Kopie dreht sich um ihren eigenen Betrag.

Es lohnt sich, eine **Liste** einem **Feld** gegenüberzustellen. Ein Feld — aus einem Bild abgetastet — wird nach **Position** im Raum gelesen: Bewege ein Objekt, und es nimmt auf, was das Feld dort trägt. Eine Liste wird nach **Elementreihenfolge** gelesen: Das dritte Element bekommt den dritten Wert, egal wo es sitzt. Beide lassen einen Eingang viele Ausgänge steuern — der eine positionsgesteuert, der andere indexgesteuert.

Die Bedienfeld-Anzeigen benennen, was ein Kabel trägt: eine Zahlenliste liest sich `values · N`, eine Punktliste liest sich `points · N` — die Anzahl `N` sagt dir auf einen Blick, wie viele Elemente auf dem Kabel sind.

## Sammeln

**Sammeln** bündelt mehrere Eingänge in eine Liste. Es beginnt mit einem einzelnen Element-Sockel und lässt jedes Mal, wenn du den letzten füllst, einen frischen wachsen, sodass du beliebig viele Zuflüsse hinzufügen kannst. Sammeln hält die Elemente jedes Eingangs getrennt — es verschmilzt oder verschweißt sie nicht — es bündelt sie nur in eine Liste, um sie weiterzutragen.

## Element bei Index

**Element bei Index** zieht ein einzelnes Element aus einer Liste zurück heraus. Gib ihm die Liste und eine Indexzahl, und es gibt genau dieses eine Element zurück. Indizes sind **0-basiert** — das erste Element ist 0 — passend zu den nummerierten Abzeichen auf dem Bildschirm. Ein negativer Index zählt vom Ende, also ist −1 das letzte Element, und ein Index über das Ende hinaus gibt nichts zurück.

## Listenlänge

**Listenlänge** zählt die Elemente einer Liste und gibt die Zahl aus. Sie zählt so, wie alles andere auch zählt — jede Region, Kurve, jeder Punkt oder Strahl ist ein Element. Speise die Anzahl in einen Zufall-Knoten, um unter so vielen Varianten zu wählen, oder in ein Muster, um eine Anzahl automatisch abzugleichen.

Weil die Anzahl eine Live-Zahl ist, verfolgt sie die Liste: Füge weiter oben ein Element hinzu oder entferne eines, und alles, was von Listenlänge angetrieben wird, passt sich von selbst an.

> [!TIP]
> Verbinde Listenlänge mit einem Zufallsgenerator, um eine Menge von Kacheln zu streuen: Die Anzahl sagt dem Wähler, wie viele Optionen existieren, sodass das Hinzufügen einer Kachel zur Menge alles ist, was nötig ist, um sie einzubeziehen.

## Eine Liste auswählen und neu anordnen

Sobald eine Liste fließt, lässt dich eine kleine Familie von Knoten **auswählen, welche Elemente behalten werden** und **in welcher Reihenfolge sie stehen** — ohne die Liste je von Hand auszupacken.

Manche behalten, den Rest verwerfen (jeder hat einen Live-**Abgelehnt**-Ausgang, sodass nichts verloren geht):

- **[Jedes N-te behalten](node-filter-by-index)** — die Liste um einen festen Schritt ausdünnen (jedes 2., jedes 3. …).
- **[Bereich behalten](node-keep-range)** — einen zusammenhängenden Block nehmen, von Start bis Start + Anzahl.
- **[Nach Muster behalten](node-keep-by-pattern)** — per Textmaske (`110`, `FTF`) oder Indexliste (`0,2,5`) auswählen, gespeist aus einem **[Text](node-text)**-Knoten.
- **[Nach Fläche behalten](node-filter-by-area)** — Regionen behalten, deren Fläche in einem Bereich liegt.

Die ganze Liste neu anordnen:

- **[Umkehren](node-reverse)** — sie Ende-für-Ende umdrehen.
- **[Zyklisch verschieben](node-shift)** — die Reihenfolge umlaufend drehen, um ein Muster neu zu phasieren.
- **[Sortieren](node-sort)** — nach einem gemessenen Schlüssel ordnen: Fläche, X, Y, Radius oder Winkel.

Diese lassen sich kombinieren: **Sortieren** nach Fläche, dann **Bereich behalten** `Start 0, Anzahl 3`, und du hast die drei größten Elemente behalten — keine Schleife, keine manuelle Indizierung.

## Eine Verschachtelungsebene: eine Liste von Gruppen

Manchmal besteht ein Element selbst aus mehreren Teilen — eine Kachel, gebaut aus mehreren Regionen. Locus unterstützt **eine Verschachtelungsebene**, sodass eine Liste ganze mehrregionige Kacheln als Mitglieder halten kann, statt alles zu losen Regionen abzuflachen.

Das ist wichtig, wenn deine Mitglieder zusammengesetzte Formen sind. Mit Verschachtelung zählt Listenlänge die **Kacheln** (nicht ihre inneren Regionen), Element bei Index gibt dir eine ganze Kachel intakt, und eine Streuung hält die Regionen jeder Kachel beim Platzieren zusammen. Eine flache, einregionige Sammlung verhält sich genau wie zuvor.

> [!CAUTION]
> **Am Build prüfen**
> Verschachtelung geht derzeit eine Ebene tief — eine Liste von Gruppen. Tiefere Bäume und Pfade auf Punkten und Strahlen sind in deiner Version möglicherweise nicht vorhanden; prüfe das anhand dessen, was dein Knotengraph meldet.
