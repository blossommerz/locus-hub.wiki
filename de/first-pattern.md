<!-- breadcrumb -->
[Home](Home) › Dein erstes Muster

‹ Zurück: [Oberflächen-Rundgang](interface-tour) | Weiter: [Grundlagen der Zeichenfläche](canvas) ›

# Erste Schritte

<!-- /breadcrumb -->

# Dein erstes Muster

*Ein kurzer praktischer Durchgang — baue eine kleine Konstruktion und steuere sie dann aus dem Knotengraphen.*

Dieser zweiteilige Durchgang baut eine kleine Konstruktion von Hand und speist sie dann in den Knotengraphen ein. Er geht von einem frischen, leeren Dokument aus, und Präzision spielt noch keine Rolle — das Ziel ist, ein Gefühl dafür zu bekommen, wie die Teile zusammenhängen.

## Teil 1: Deine erste Konstruktion

Teil 1 zeigt die zwei Ideen, die Locus ausmachen: Geometrie bleibt **assoziativ** — sie aktualisiert sich, sobald sich ihre Eingaben bewegen —, und ein Punkt kann **auf einer Kurve fixiert** werden, sodass er daran entlanggleitet.

### Zeichne zwei Punkte

<p align="center"><a href="../images/first-pattern/two-points.png"><img src="../images/first-pattern/two-points.png" width="100%" alt="Zwei freie Punkte, A und B, auf der Zeichenfläche"></a></p>

Wähle **Zeichnen ▸ Punkt** und klicke zweimal auf die Zeichenfläche, um zwei Punkte abzulegen. Drücke dann **Esc**.

> [!IMPORTANT]
> **Drücke Escape zwischen den Befehlen.** Escape tut zwei Dinge: es beendet das Werkzeug, in dem du gerade bist, *und* es hebt deine aktuelle Auswahl auf. Dieser zweite Teil ist wichtig — die meisten Locus-Befehle greifen sich, wenn möglich, jede bereits ausgewählte Geometrie und verwenden sie als ihre Eingabe, sodass eine übrig gebliebene Auswahl unbemerkt in deinen nächsten Befehl einfließen und ändern kann, was er tut. **Esc** zuerst zu drücken, gibt jedem Befehl eine saubere Ausgangslage. Bau dir jetzt die Gewohnheit an: **Befehl → Escape → nächster Befehl.**

### Zeichne den Kreis

<p align="center"><a href="../images/first-pattern/circle.png"><img src="../images/first-pattern/circle.png" width="100%" alt="Ein Kreis, gebaut aus den zwei Punkten — A im Zentrum, B am Rand"></a></p>

Wähle **Zeichnen ▸ Kreis: Zentrum + Punkt**. Klicke den ersten Punkt an, um das Zentrum festzulegen, dann den zweiten Punkt, um den Radius festzulegen — ein Kreis erscheint, der durch diesen zweiten Punkt verläuft. Drücke dann **Esc**.

### Beobachte, wie es verbunden bleibt

Greife einen der beiden Punkte und bewege ihn. Der Kreis folgt — ziehe das Zentrum, und der ganze Kreis gleitet mit; ziehe den äußeren Punkt, und der Kreis wächst oder schrumpft. Das ist **Assoziativität**: Der Kreis merkt sich, dass er durch diese zwei Punkte definiert ist, und aktualisiert sich, sobald sie sich ändern.

### Fixiere einen Punkt auf dem Kreis

<p align="center"><a href="../images/first-pattern/glider.png"><img src="../images/first-pattern/glider.png" width="100%" alt="Ein Segment vom Gleiter C auf dem Kreis zum Punkt B"></a></p>

1. Drücke **Esc**, um jede Auswahl aufzuheben, dann wähle **Zeichnen ▸ Segment**.
2. Klicke den Punkt an, der **auf** dem Kreis liegt, dann klicke **irgendwo entlang des Kreises selbst** für das ferne Ende des Segments. Weil dieser zweite Klick auf dem Kreis landet, bindet Locus den neuen Punkt daran — ein **Gleiter** — und zeichnet ein Segment zwischen den beiden Punkten. Drücke dann **Esc**.

### Beobachte, wie der Gleiter fixiert bleibt

Greife den neuen Punkt und bewege ihn. Statt sich frei zu bewegen, **gleitet er entlang des Kreises** — er ist an diese Kurve gebunden, nicht an eine feste Stelle im Raum.

Ziehe jetzt erneut den ursprünglichen äußeren Punkt, um den Kreis in der Größe zu ändern. Der Gleiter bleibt auf dem Kreis, während dieser seine Größe ändert — er ist an die Kurve gebunden, also reist er, wohin die Kurve auch geht.

Das ist die ganze Idee in einer kleinen Skizze: Jedes Objekt merkt sich, was es definiert, und ein Punkt kann eine Kurve reiten, wohin diese Kurve auch führt.

## Teil 2: Deine Geometrie in Knoten verwenden

Teil 1 blieb im Modellierfenster. Teil 2 schickt diese Geometrie hinüber ins Knotenfenster, wo du sie wiederholen und transformieren kannst — und alles bleibt mit der Konstruktion verbunden, die du gezeichnet hast.

### Schicke die Geometrie in den Knotengraphen

<a href="../images/first-pattern/reference.png"><img src="../images/first-pattern/reference.png" width="100%" alt="Das Segment s1 und der Punkt A, referenziert ins Knotenfenster als zwei Referenz-Knoten (links eingekerbt)"></a>

1. Drücke **Esc**, um deine Auswahl aufzuheben. Dann **Umschalt-Klick** auf den **Zentrumspunkt** des Kreises und das **Segment**, das du gezeichnet hast, sodass beide ausgewählt sind.
2. Wähle **Bearbeiten ▸ Referenz in Knoten**. Zwei Knoten erscheinen im Knotenfenster, einer für jedes Objekt. Jeder trägt eine kleine **Kerbe am linken Rand** — das Zeichen, dass er aus dem Modellierfenster stammt. (Das sind **[Referenz](reference)**-Knoten: lebende Zeiger zurück auf deine Konstruktion.)

> [!TIP]
> Klicke einen Referenz-Knoten im Knotenfenster an, und sein Objekt leuchtet im Modellierfenster auf — eine schnelle Methode, um sicherzugehen, auf welches Konstruktionsobjekt ein Eingangsknoten zeigt.

### Drehe sie im Knotengraphen

<a href="../images/first-pattern/rotate.png"><img src="../images/first-pattern/rotate.png" width="100%" alt="Der Drehen-Knoten, verdrahtet mit dem Segment s1 (Geometrie) und Punkt A (Zentrum), Winkel 45 — das Modell zeigt das ursprüngliche Segment und eine gedrehte Kopie"></a>

1. Klicke ins Knotenfenster, dann wähle **Transformieren ▸ Drehen**, um einen Drehen-Knoten abzulegen.
2. Ziehe vom **Geometrie**-Sockel deines Segment-Knotens zum **Geometrie**-Sockel des Drehen-Knotens. Ziehe dann den Knoten des **Zentrumspunkts** in den **Zentrum**-Sockel des Drehen-Knotens.
3. Drehen dreht das Segment um diesen Zentrumspunkt — um einen festgelegten **Winkel**, wiederholt eine festgelegte Anzahl von Malen — seinen **Wiederholen**-Wert.

> [!NOTE]
> **Welche Richtung ist positiv?** Ein **positiver Winkel dreht im Uhrzeigersinn**, und ein **negativer Winkel dreht gegen den Uhrzeigersinn** — das Gegenteil der Gegen-den-Uhrzeigersinn-Richtung, die du vielleicht aus dem Matheunterricht kennst.

### Sieh, was ein Knoten tut

Klicke den **Drehen**-Knoten an. Sein Ergebnis leuchtet im Modellierfenster auf, sodass du die gedrehten Kopien sehen kannst. Doppelklicke den Knoten, um seinen **Winkel** und **Wiederholen**-Wert zu ändern, und beobachte, wie sich die Hervorhebung dabei aktualisiert.

Klicke neben den Knoten, und die Hervorhebung verschwindet. Das ist die allgemeine Regel: **wähle jederzeit einen beliebigen Knoten aus, um seine Ausgabe in der Vorschau zu sehen**, hervorgehoben im Modell — so prüfst du, was jeder Schritt erzeugt.

### Behalte die Vorschau auf dem Bildschirm

<a href="../images/first-pattern/preview.png"><img src="../images/first-pattern/preview.png" width="100%" alt="Der Geometrie-Ausgang des Drehen-Knotens, verdrahtet in einen Vorschau-Knoten, hält das Ergebnis auf dem Bildschirm"></a>

1. Um ein Ergebnis sichtbar zu halten, auch wenn nichts ausgewählt ist, wähle **Anzeige ▸ Vorschau**, um einen Vorschau-Knoten hinzuzufügen.
2. Stecke die aus **Drehen** herausfließende Geometrie in den **Vorschau**-Knoten. Die gedrehten Kopien bleiben nun von selbst im Modellierfenster sichtbar.

### Alles bleibt live

Geh zurück ins Modellierfenster und ziehe einen deiner Punkte. Der Kreis ändert seine Größe, das Segment und sein Gleiter folgen, und die gedrehten Kopien aktualisieren sich gleich mit — die ganze Kette bleibt verbunden, vom ersten Punkt, den du gesetzt hast, bis hinein in den Knotengraphen.

## Teil 3: Änderungen mit Schiebereglern interaktiv machen

<a href="../images/first-pattern/slider.png"><img src="../images/first-pattern/slider.png" width="100%" alt="Der Schieberegler, eingestellt auf Wert 3, Min 1, Max 10, Schritt 1, verdrahtet in den Wiederholen-Eingang des Drehen-Knotens — das Modell zeigt drei Linien, die von C aus fächern"></a>

Im Moment ist der **Wiederholen**-Wert des Drehen-Knotens eine feste Zahl, die du von Hand bearbeitest. Ein **Schieberegler** macht daraus eine Steuerung, die du ziehen kannst — und weil die ganze Kette live ist, reagiert das Muster, während du ihn bewegst.

1. Wähle zurück im Knotenfenster **Eingabe ▸ Schieberegler**, um einen Schieberegler-Knoten abzulegen.
2. Doppelklicke die Zahl des Schiebereglers, um seine Konfiguration zu öffnen, und stelle **Wert 3, Min 1, Max 10, Schritt 1** ein — ein Ganzzahl-Schieberegler von 1 bis 10, eingestellt auf 3.
3. Doppelklicke den Drehen-Knoten und stelle seinen **Winkel** auf **10°**.
4. Ziehe vom Ausgang des Schiebereglers in den **Wiederholen**-Sockel des Drehen-Knotens.
5. Ziehe jetzt den Schieberegler. Die Anzahl der gedrehten Kopien ändert sich in Echtzeit — beobachte, wie die Kopien in der Vorschau erscheinen und verschwinden, während du ihn bewegst.

Alles Vorgelagerte gilt weiterhin: bewege einen Punkt im Modellierfenster, und die Kopien drehen sich neu um ihn; verschiebe den Wert, und die Anzahl ändert sich mit — die Konstruktion, der Knotengraph und der Schieberegler sind alle ein zusammenhängendes System.

## Teil 4: Echtes Programmieren im Knotensystem

<a href="../images/first-pattern/program.png"><img src="../images/first-pattern/program.png" width="100%" alt="Der Schieberegler (8) speist einen Rechnen-Knoten, der 360 ÷ 8 = 45° in den Winkel von Drehen berechnet, mit acht Linien, die im Modell einen gleichmäßigen Stern bilden"></a>

Der Schieberegler legt fest, wie viele Kopien du bekommst — aber bei den meisten Werten füllen diese Kopien den Kreis nicht gleichmäßig. Lass uns das mit ein wenig Arithmetik beheben und das Ganze in ein kleines Programm verwandeln.

Die Idee: Ein Kreis hat **360°**. Teile 360 durch die Anzahl der Linien, die du hast, und du bekommst genau den Winkel, um den jede Linie sich drehen soll, um gleichmäßig ringsum zu landen. Acht Linien → 45° je; zwölf Linien → 30° je. Der Knotengraph kann diese Rechnung live für dich erledigen.

1. Wähle im Knotenfenster **Daten ▸ Rechnen**, um einen Rechnen-Knoten abzulegen.
2. Stelle seine **obere Zahl auf 360**, und stelle seine Operation auf **Dividieren**.
3. Ziehe deinen **Schieberegler** in die **zweite Zahl** des Rechnen-Knotens — der Knotengraph berechnet jetzt 360 ÷ (Schieberegler).
4. Stelle den Schieberegler auf **8**, dann fahre über den Ausgang des Rechnen-Knotens, um ihn zu prüfen: den Kreis in 8 Teile zu teilen ergibt **45°** je.
5. Ziehe den Ausgang des Rechnen-Knotens in den **Winkel**-Sockel des Drehen-Knotens.

Jetzt ist der Winkel keine feste Zahl mehr — er wird *berechnet*, aus demselben Schieberegler, der die Anzahl festlegt. Ziehe den Schieberegler, und der Kreis bleibt bei jedem Wert gleichmäßig voller Linien: mehr Linien bedeutet einen kleineren Winkel, weniger Linien einen breiteren — immer die vollen 360° füllend.

> [!TIP]
> Wenn dir die Elementnummern auf der Zeichenfläche im Weg sind, schalte den **Zahlen**-Schalter am Vorschau-Knoten aus.

Zum Abschluss geh zurück ins Modellierfenster und bewege irgendeinen deiner ursprünglichen Punkte. Der ganze Fächer von Linien folgt der Änderung — die Konstruktion, die Arithmetik und der Schieberegler sind alle ein zusammenhängendes System.

**Herzlichen Glückwunsch — du hast gerade ein Programm geschrieben.** Du hast eine Beziehung beschrieben — *die Kopien sollen den Kreis immer füllen, egal wie viele es sind* —, sie einmal verdrahtet, und jetzt gilt sie, egal was du änderst. Das ist es, was Bauen im Knotengraphen bedeutet: nicht ein Ergebnis zeichnen, sondern beschreiben, wie sich das Ergebnis verhalten soll.

## Teil 5: Den Kreis schließen

Dein Fächer aus Linien sieht fertig aus — aber versuche, eine der gedrehten Kopien im Modellierfenster anzuklicken. Du kannst nicht. Sie gleiten direkt an deinem Cursor vorbei. Diese Kopien sind **Geister**: eine Live-Vorschau dessen, was der Drehen-Knoten erzeugt, keine echte Geometrie, die du greifen, messen oder darauf aufbauen kannst. Um sie dauerhaft ins Modell zu holen, **realisierst** du sie.

<a href="../images/first-pattern/realize.png"><img src="../images/first-pattern/realize.png" width="100%" alt="Der Ausgang des Drehen-Knotens, verdrahtet in einen Realisieren-Knoten, mit einer neuen Gruppe von acht soliden Segmenten, die in der Modellansicht erscheint"></a>

1. **Lösche im Knotenfenster den Vorschau-Knoten** — du bist dabei, ihn durch etwas zu ersetzen, das echte Geometrie erzeugt.
2. Wähle **Anzeige ▸ Realisieren**, um einen **Realisieren**-Knoten abzulegen.
3. Ziehe den Ausgang des Drehen-Knotens in den Realisieren-Knoten, und beobachte das Modellierfenster: eine **neue Gruppe von Geometrie** erscheint — diesmal solide, nicht geisterhaft.

Geh jetzt zurück ins Modellierfenster und klicke eine dieser Linien an. Sie wird ausgewählt, und die **Hervorhebungsspur** leuchtet auf, um dir zu zeigen, woher sie kommt: die Gruppe wird hervorgehoben, und zurück im Knotenfenster wird auch der Realisieren-Knoten hervorgehoben, der sie erzeugt hat. Wähle den **Realisieren-Knoten** aus, und *die gesamte* realisierte Geometrie wird auf einmal hervorgehoben — Knoten und Geometrie sind zwei Enden derselben Sache.

### Auf realisierter Geometrie aufbauen

Weil die realisierten Linien echte Objekte sind, kannst du auf ihnen konstruieren — einen Kreis zentriert auf einer von ihnen zeichnen, einen Punkt an einer anderen fixieren —, und diese neuen Objekte bleiben fixiert und verfolgen die realisierte Geometrie, während sich deine Konstruktion vorgelagert ändert.

<a href="../images/first-pattern/realize-build.png"><img src="../images/first-pattern/realize-build.png" width="100%" alt="Ein neuer Kreis, gebaut auf der realisierten Geometrie, bleibt an sie fixiert"></a>

> [!CAUTION]
> Verlass dich noch nicht darauf. Die realisierte Geometrie wird **jedes Mal neu erzeugt, wenn sich die Anzahl ändert** — alles, was du darauf aufgebaut hast, kann dir also unter den Händen neu gebaut werden, mit unerwarteten Ergebnissen, wenn du den Schieberegler ziehst. Betrachte das als Vorschau dessen, was möglich ist, sobald du mehr Erfahrung hast — nicht als Fundament, auf dem du heute schon ein fertiges Muster baust.

Du bist jetzt einmal ganz um den Kreis herumgegangen: eine Konstruktion im Modellierfenster, geschickt in den Knotengraphen, gedreht, von einem Schieberegler gesteuert, von etwas Arithmetik geformt, und zurück ins Modell als echte Geometrie gebracht. Das ist Locus Studio von Anfang bis Ende.

## Verwandt

- [Community & Support](community) — stelle Fragen, teile deine Arbeit und hole dir eine Lizenz.
