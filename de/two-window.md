<!-- breadcrumb -->
[Home](Home) › Zwei-Fenster-Modus

‹ Zurück: [In Knoten umwandeln](convert-to-nodes) | Weiter: [Die 17 Tapetengruppen](wallpaper-groups) ›

# Brücke zwischen Modellieren und Knoten

<!-- /breadcrumb -->

# Zwei-Fenster-Modus

*Öffne die Fenster Modellieren und Knoten als separate Fenster, die synchron bleiben.*

<p align="center"><a href="../images/de/diagrams/two-window.png"><img src="../images/de/diagrams/two-window.png" width="100%" alt="Zwei App-Fenster nebeneinander. Das Modellierfenster enthält die handgezeichnete Konstruktion (ein Sechseck mit seinen definierenden Punkten) und besitzt die Konstruktion; das Knotenfenster enthält den Knotengraphen (Schieberegler → Muster → Vorschau) und besitzt den Knotengraphen. Eine zweiseitige gestrichelte Verbindung, beschriftet mit „synchron", verläuft zwischen ihnen — nur die Eingänge reisen hinüber, und jedes Fenster erzeugt seine Geometrie lokal neu."></a></p>

Standardmäßig teilen sich die Bereiche Modellieren und Knoten ein Fenster, geteilt durch eine Trennlinie. Du kannst
sie auch als **zwei separate Fenster** öffnen — nützlich auf einem kleinen Bildschirm (ein großes Modell-
fenster plus ein kleines Knotenfenster zum Optimieren von Schiebereglern) oder über zwei Bildschirme.

## Ein zweites Fenster öffnen

Wähle im **Fenster**-Menü **Knoteneditor in neuem Fenster öffnen**. Der Knoteneditor
öffnet sich in seinem eigenen Fenster, und das Hauptfenster wechselt dazu, nur das Modell zu zeigen — beide
bleiben synchron.

Das klassische Einzelfenster-Layout bleibt unverändert; der Zwei-Fenster-Modus ist rein additiv.

## Zurück in ein Fenster zusammenführen

Wenn du fertig bist, wähle **Fenster zusammenführen** aus dem **Fenster**-Menü, um den Knoten-
editor zurück in das Hauptfenster einzudocken und zum Einzelfenster-Layout mit geteiltem Bereich zurückzukehren. Die zwei
Ansichten führen sich zurück zu einem Fenster mit der Trennlinie dazwischen zusammen, genau da, wo du aufgehört hast
— nichts im Graphen oder der Konstruktion geht auf dem Hin- und Rückweg verloren. (Wenn die Fenster
bereits zusammengeführt sind, sagt der Befehl das einfach.)

## Wie die beiden Fenster synchron bleiben

Jedes Fenster führt die vollständige App aus und berechnet seine eigene Geometrie; nur die kompakten
**Eingänge** reisen zwischen ihnen — der Knotengraph und die handgezeichnete Konstruktion. Die
erzeugte Geometrie (wie ein Halbtonfeld) wird lokal in jedem Fenster neu erzeugt, nicht
über die Leitung gesendet.

Der Besitz ist aufgeteilt, damit sich Bearbeitungen nie gegenseitig überschreiben: Das **Knotenfenster
besitzt den Knotengraphen**, das **Modellfenster besitzt die Konstruktion**, und jedes sendet nur seine eigene
Seite. Füge im Knotenfenster einen Schieberegler hinzu, und beobachte, wie das Modell reagiert; zeichne im
Modellfenster einen Punkt, und der Knotengraph sieht ihn.

## Gut zu wissen

- Das **Datei**-Menü lebt nur im Modellfenster — es besitzt das Dokument, sodass es
  einen Speicherbesitzer gibt.
- **⌘S funktioniert weiterhin vom Knotenfenster aus.** Auch wenn nur das Modellfenster das
  Datei-Menü trägt, leitet ein Druck auf Speichern im Knotenfenster durch zu diesem einen Speicherbesitzer
  und schreibt das Dokument — du musst nicht erst zum Modellfenster zurückklicken.
- Die native Menüleiste folgt, welches Fenster auch immer fokussiert ist.

> [!CAUTION]
> **Desktop-Funktion, noch in Entwicklung**
> Der Zwei-Fenster-Modus ist eine Desktop-App-Funktion (ein zweiter Browser-Tab ist das Äquivalent im
> Entwicklungsmodus). Ein paar Verfeinerungen — Rückgängig über Fenster hinweg, Drag-and-Drop über Fenster hinweg — sind
> noch in Arbeit. Prüfe das aktuelle Verhalten gegen den Build.
