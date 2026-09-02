<!-- breadcrumb -->
[Home](Home) › Transformationswerkzeuge

‹ Zurück: [Objekte auswählen](selection) | Weiter: [Duplizieren, Ablösen & Besitz](duplicate-detach) ›

# Modellieren — Bearbeiten

<!-- /breadcrumb -->

# Transformationswerkzeuge

*Verschiebe, drehe, skaliere und spiegle ganze Objekte als lebende Konstruktionen — sodass das Bearbeiten der Quelle das Ergebnis aktualisiert.*

## Das Transformieren-Menü

<p align="center"><a href="../images/de/diagrams/transform-tools.png"><img src="../images/de/diagrams/transform-tools.png" width="100%" alt="Die vier Leinwand-Transformationswerkzeuge, jedes an einem L-förmigen Motiv. Verschieben: die Quelle entlang eines Vektors zu einer verschobenen Kopie gezogen. Skalieren: eine skalierte Kopie, von einem Zentrum entlang Projektionsstrahlen gewachsen. Drehen: das Original bei 9 Uhr im Uhrzeigersinn um ein Zentrum zu einer gedrehten Kopie geschwenkt. Spiegeln: eine reflektierte Kopie über eine Spiegellinie, ihre Händigkeit umgekehrt. In jedem ist die Quelle neutral, das Ergebnis akzentfarben, und die Steuerung des Werkzeugs (Vektor, Zentrum, Bogen, Achse) in Grau."></a></p>

Das Transformieren-Menü hält vier Wege, ein Objekt direkt auf der Leinwand umzuformen:
**Verschieben**, **Skalieren**, **Drehen** und **Spiegeln** (reflektieren). Jedes nimmt ein
bestehendes Objekt — oder eine ganze Gruppe — und erzeugt ein lebendes Ergebnis gleicher Art.

Wähle vor dem Transformieren die Punkte aus, auf die du wirken willst. **Wurzeln
auswählen** zuerst auszuführen ist die übliche Einrichtung: Es erfasst die grundlegenden
Punkte, sodass sich die ganze Konstruktion gemeinsam bewegt, während alles darauf Aufgebaute
verbunden bleibt. Siehe [Objekte auswählen](selection).

### Verschieben, Skalieren, Drehen

Diese drei teilen eine Interaktion. Du wählst ein **Zentrum**, um das herum du arbeitest, dann einen
**Referenz**punkt, dann ziehst du einen **Griff**:

- **Verschieben** — gleitet die Auswahl um den Betrag, den du ziehst, kein Skalieren oder Drehen.
- **Skalieren** — ändert die Größe um das Zentrum; wie weit der Griff vom Zentrum
  gegenüber der Referenz sitzt, legt den Faktor fest.
- **Drehen** — dreht sich um das Zentrum um den Winkel zwischen Referenz und
  Griff.

Du kannst auch exakte Werte eintippen. Drücke während des Ablaufs eine Zifferntaste, um ein
Wertfeld zu öffnen — einen Faktor für Skalieren, Grad für Drehen, oder einen Versatz für
Verschieben — und wende ihn präzise an.

> [!NOTE]
> Drehung zählt **positive Grad als im Uhrzeigersinn** auf dem Bildschirm.

Während du ziehst, zeichnet Locus Rückmeldung für die Operation: einen Kreis und eine Linie für
Skalieren, Speichen und einen Bogen für Drehen, einen Vektor für Verschieben. Referenz- und
Griff-Klicks rasten an Schnittpunkten und auf nahen Kurven ein.

### Spiegeln (reflektieren)

Spiegeln reflektiert ein ganzes Objekt über eine Achse zu einem **lebenden Spiegelbild** derselben
Art — Segmente bleiben Segmente, Bögen bleiben Bögen, Kreise behalten ihren Radius,
und Gruppen reflektieren ihre Mitglieder. Es ist ein Auswahlbefehl: Wähle das Objekt/die Objekte
zum Reflektieren plus eine Linie, ein Segment oder einen Strahl als Spiegelachse, dann führe Spiegeln
aus. Wenn eine einzelne unendliche Linie ausgewählt ist, ist das die Achse; andernfalls wird die
zuletzt ausgewählte Linie benutzt.

## Das sind assoziative Konstruktionen

<p align="center"><a href="../images/de/diagrams/transform-assoc.png"><img src="../images/de/diagrams/transform-assoc.png" width="90%" alt="Ein Spiegel als lebende Konstruktion. Vorher: ein Original-L und seine Spiegelkopie über die Achse. Nach dem Bearbeiten des Originals — sein senkrechter Zinken doppelt so hoch gezeichnet — aktualisiert sich die Spiegelkopie automatisch passend. Die Kopie folgt der Quelle."></a></p>

Das Entscheidende am Transformieren-Menü: Jedes Ergebnis bleibt mit seiner **Quelle
verknüpft**. Wenn du zurückgehst und das Original bewegst, die Größe änderst oder bearbeitest, aktualisiert sich die transformierte
Kopie automatisch passend. Lösche die Quelle (oder die Achse, bei einem
Spiegel), und das Ergebnis geht mit ihr. Das ist es, was diese zu echten
Konstruktionen macht, statt zu einmaligen Bearbeitungen.

> [!TIP]
> Weil die Verknüpfung lebendig ist, kannst du ein Motiv grob anlegen, es spiegeln oder anordnen und dann
> das Original weiter verfeinern — die ganze Anordnung folgt mit.

## Nicht dasselbe wie Knotengraph-Anordnungen

Verwechsle diese Konstruktions-Transformationen nicht mit den Anordnungs-Knoten im Knoten-
graphen, die viele Kopien auf einem Raster ausstempeln:

- **Muster** — ein einfaches orthogonales Raster: eine Anzahl und ein Abstand in X und Y.
- **Muster: Gerichtet** — kachelt entlang zweier beliebiger Richtungen statt gerader
  Reihen und Spalten, für gescherte, schiefe, hexagonale oder zentrierte Gitter. Es
  bietet auch eine **Upright**-Option, um ein schiefes Gitter davon abzuhalten, sich zu neigen, sodass
  der Gesamtblock zum Rechteckigen tendiert, während jede Zelle trotzdem exakt auf
  dem Gitter landet.

Greife zum Transformieren-Menü, wenn du ein bestimmtes Objekt bewegen oder reflektieren willst und willst, dass
Bearbeitungen folgen; greife zu den Anordnungs-Knoten, wenn du ein Feld von Wiederholungen willst. Siehe den
[Knotengraphen](node-library) für Anordnungen.
