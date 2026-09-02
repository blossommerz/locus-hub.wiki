<!-- breadcrumb -->
[Home](Home) › Oberflächen-Rundgang

‹ Vorheriges Thema: [Grundkonzepte](core-concepts) | Nächstes Thema: [Dein erstes Muster](first-pattern) ›

# Erste Schritte

<!-- /breadcrumb -->

# Ein Rundgang durch die Oberfläche

*Die Menüleiste, das Modellierfenster, das Ebenen-Bedienfeld, das Knotenfenster und die Befehlspalette.*

Wenn Locus öffnet, bekommst du ein **leeres Dokument** — keine Demo-Szene — aufgeteilt auf die
beiden Arbeitsbereiche. Hier ist, was auf dem Bildschirm zu sehen ist.

## Die Menüleiste

In der Desktop-App steuert Locus eine **echte native Menüleiste** — quer über den
Bildschirm auf macOS oder quer über das Fenster auf Windows. Bei fokussiertem Modellfenster laufen die Menüs **Datei · Bearbeiten · Ansicht · Zeichnen · Konstruieren · Kombinieren · Transformieren ·
Auswählen · Fenster · Hilfe** (plus das App-Menü auf macOS). Die Leiste ist
**kontextsensitiv**: Sie zeigt die Modellier-Menüs, wenn das Modellfenster fokussiert ist,
und die Knoten-Menüs, wenn das Knotenfenster fokussiert ist.

<p align="center"><a href="../images/interface-tour/menubar-mac.png"><img src="../images/interface-tour/menubar-mac.png" width="100%" alt="Die macOS-Menüleiste: das Apple-Menü, dann Locus Studio, Datei, Bearbeiten, Ansicht, Zeichnen, Konstruieren, Kombinieren, Transformieren, Auswählen, Fenster, Hilfe"></a></p>

<p align="center"><a href="../images/interface-tour/menubar-win.png"><img src="../images/interface-tour/menubar-win.png" width="100%" alt="Die Windows-Menüleiste innerhalb der Titelleiste des Fensters: Datei, Bearbeiten, Ansicht, Zeichnen, Konstruieren, Kombinieren, Transformieren, Auswählen, Fenster, Hilfe, jeweils mit unterstrichenem Zugriffstasten-Buchstaben"></a></p>

Innerhalb des Modellfensters gibt es außerdem eine **Icon-Menüleiste** — dieselben Menüs, dargestellt als
sprachunabhängige Icons, sodass die Werkzeuge sich gleich lesen, egal in welcher Sprache du arbeitest.
Fahre über ein Icon, und eine Kurzinfo nennt seinen Namen und eine einzeilige Beschreibung.

<p align="center"><a href="../images/interface-tour/icon-menubar.png"><img src="../images/interface-tour/icon-menubar.png" width="100%" alt="Die Icon-Menüleiste des Modellfensters — Datei, Bearbeiten, Ansicht, Zeichnen, Konstruieren, Kombinieren, Transformieren, Auswählen, Fenster und eine Hilfe-Scheibe, alles als Icons — mit geöffnetem Zeichnen-Menü, das seine vollständige Werkzeugliste zeigt (Auswählen, Punkt, Segment, Linie, Strahl, Kreis: Zentrum + Punkt, Kreis: Zentrum + Radius, Kreis: Durch 3 Punkte, Lineal, Zirkel, Zirkel: Radius, Bogen, Ellipse, Elliptischer Bogen, Rechteck: XY-ausgerichtet, Rechteck: Gerichtet, Quadrat, Maß), und einer Hover-Kurzinfo, die Kreis: Zentrum + Punkt benennt"></a></p>

> [!NOTE]
> **Datei lebt auf der Modellier-Seite**
> Das **Datei**-Menü (Neu / Öffnen / Speichern / Exportieren) gehört zum Modellfenster — es
> besitzt das Dokument. Wenn du zwei Fenster nutzt, hat das Knotenfenster kein Datei-Menü.

## Das Modellierfenster

<a href="../images/interface-tour/modeling-and-layers.png"><img src="../images/interface-tour/modeling-and-layers.png" width="100%" alt="Das Modellierfenster links — ein Kreis durch die Punkte A und B auf den Ursprungsachsen — neben dem Ebenen-Bedienfeld rechts, das die Konstruktionshierarchie auflistet: eine senkrechte Linie L2, der Kreis c1 (ausgewählt) mit seinem ZENTRUM A und RADIUS B, Linie L1, sowie die Punkte B und A"></a>

Die Konstruktions-Zeichenfläche, meist links. Hier zeichnest du mit Werkzeugen: wähle ein Werkzeug
(aus einer Werkzeugleiste, einem Menü oder der Befehlspalette), dann klicke auf die Zeichenfläche, um
Punkte zu platzieren und Objekte zu bauen. Die Zeichenfläche hat ein optionales **Raster** und **Ursprungsachsen**
(umschaltbar im Ansicht-Menü). Scrollen zum Zoomen, den leeren Hintergrund ziehen zum Schwenken.

## Das Ebenen-Bedienfeld

<a href="../images/interface-tour/layers-panel.png"><img src="../images/interface-tour/layers-panel.png" width="360" alt="Das Ebenen-Bedienfeld listet eine Konstruktion auf: eine senkrechte Linie und ihre Quellen, einen Kreis mit seinen ZENTRUM- und RADIUS-Punkten sowie die freien Punkte A und B, mit der Stil-Leiste am unteren Rand"></a>

Neben der Zeichenfläche listet das Ebenen-Bedienfeld alles in deiner Konstruktion auf, mit
Hierarchie. Von hier aus kannst du Objekte auswählen, sie **gruppieren**, **umbenennen**, umstylen
(Kontur, Füllung, Deckkraft), sie **ein-/ausblenden** und — bei Objekten, die durch andere
Objekte definiert sind — **ihre Quellen neu zuweisen**. Die Auswahl geht in beide Richtungen: Auswählen im Bedienfeld
hebt es auf der Zeichenfläche hervor, und umgekehrt.

Jedes Icon, jeder Chip und jede Stiloption wird auf der vollständigen Seite **[Ebenen-Bedienfeld](layers-panel)** aufgeschlüsselt.

> [!TIP]
> Die Zeichenfläche und das Ebenen-Bedienfeld sind zwei Ansichten derselben Konstruktion. Der Kreis **c1** auf der Zeichenfläche ist die hervorgehobene Zeile **c1** im Bedienfeld, und **ZENTRUM** und **RADIUS** darunter sind die Punkte **A** und **B**, aus denen er gebaut wurde — wähle an einer Stelle aus, und es leuchtet an der anderen auf.

## Das Knotenfenster

<a href="../images/interface-tour/nodes-window.png"><img src="../images/interface-tour/nodes-window.png" width="100%" alt="Das Knotenfenster: ein Kachel-Knoten und ein Versatz-Schieberegler speisen einen Versatz-Knoten, dessen Ausgang in einen p1-Cluster (ein gestapelter Cluster-Knoten) läuft, dann in einen Stil-Knoten und schließlich in einen Vorschau-Knoten (Geometrie, Sichtbar, Zahlen). Zwei Farbe-Knoten sind mit den Füllung- und Kontur-Eingängen des Stil-Knotens verdrahtet. Kabel sind farbcodiert: orange für Geometrie (Regionen), traubenfarben für Zahlen und gelb für Farbe."></a>

Der Dataflow-Knotengraph, meist rechts. Knoten sind Kästen mit **Eingangssockeln** auf
der einen Seite und **Ausgangssockeln** auf der anderen; du ziehst ein **Kabel** von einem Ausgang zu
einem Eingang, um Daten entlangzuleiten. Der Knotengraph wertet live aus — ändere einen Wert weiter oben,
und alles Nachgelagerte berechnet sich neu.

Sockel und ihre Kabel sind **nach Datentyp farbcodiert** — Geometrie, Zahlen, Farbe — sodass du auf einen Blick erkennst, was jede Verbindung trägt.

## Die Befehlspalette

<a href="../images/interface-tour/command-palette.png"><img src="../images/interface-tour/command-palette.png" width="480" alt="Die Befehlspalette mit eingegebenem 'ci', das Befehle unscharf abgleicht: Kreis: Zentrum + Punkt (hervorgehoben), Kreis: Zentrum + Radius, Kreis: Durch 3 Punkte, Linie: Tangente an Kreis, Aufräumen: Zusammenfallende Punkte verschmelzen, In Ansicht zentrieren, und mehr"></a>

Eine durchsuchbare Liste jedes Befehls und Knotens, jeweils mit einer kurzen Beschreibung. Sie **lernt außerdem deinen Arbeitsablauf** und lässt die Befehle, die du am häufigsten nutzt, nach oben schweben. Sobald du ein paar Befehle gelernt hast und die Palette gelernt hat, wie du arbeitest, kannst du sie fast augenblicklich ausführen — tippe einfach ein paar Buchstaben und drücke Enter. Und wenn du dich nicht erinnerst, unter welchem Menü etwas liegt, ist die Palette der schnellste Weg hinein.

## Die Statusleiste

Am unteren Rand des Modellier-Viewports ist eine **Statusleiste** mit drei Zonen fixiert:

<p align="center"><a href="../images/interface-tour/statusbar.png"><img src="../images/interface-tour/statusbar.png" width="100%" alt="Die Statusleiste: eine linke Zone, gefüllt mit der Themenfarbe, liest 'Kreis: Zentrum + Punkt — Zentrum anklicken', eine mittlere Zone liest 'Gespeichert', und eine rechte Zone zeigt 'Locus Studio v0.1.335'"></a></p>

- **Links — der aktive Befehl.** Wenn ein Werkzeug oder Befehl aktiv ist, füllt sich diese Zone mit deiner Themenfarbe und zeigt den Befehl und seinen nächsten Eingabe-Hinweis („Zentrum anklicken", „den zweiten Punkt anklicken"). Im Ruhezustand steht dort ein gedämpftes **Bereit**. Es ist die Antwort auf einen Blick: „Läuft ein Befehl, und was braucht er als Nächstes?"
- **Mitte — Meldungen.** Vorübergehende Hinweise — gespeichert, exportiert, Warnungen — erscheinen hier und verblassen.
- **Rechts — die Version.** Die Locus-Studio-Version, die du gerade ausführst.

## Weiter

Bereit, etwas zu bauen? Weiter zu **[Dein erstes Muster](first-pattern)**.

## Siehe auch

- [Community & Support](community) — Fragen stellen, deine Arbeit teilen und eine Lizenz erhalten.
