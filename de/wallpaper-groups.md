<!-- breadcrumb -->
[Home](Home) › Die 17 Tapetengruppen

‹ Zurück: [Zwei-Fenster-Modus](two-window) | Weiter: [Schiefes Gitter](oblique-lattice) ›

# Muster & Symmetrie

<!-- /breadcrumb -->

# Die 17 Tapetengruppen

*Wie Locus die 17 Symmetrietypen sich wiederholender Muster als fertige Cluster-Voreinstellungen ausliefert, die du mit einem Motiv fütterst.*

Jedes Muster, das sich über eine flache Fläche wiederholt — eine Kachel, ein Textil, eine Anhängerfläche — gehört zu genau einem von **17 Symmetrietypen**. Mathematiker nennen sie die Tapetengruppen. Sie sind die vollständige Menge: Jedes Kante-an-Kante sich wiederholende 2D-Muster der Welt, egal wie ornamental, ist auf einem dieser 17 Skelette aus Spiegeln, Drehungen und Verschiebungen aufgebaut. Lerne, mit den Gruppen zu arbeiten, und du kannst jedes sich wiederholende Design absichtlich reproduzieren, variieren oder erfinden, statt durch Ausprobieren.

Die kurzen Codes, die durchgehend auf diesen Seiten verwendet werden — `p4m`, `cmm`, `p6m` — sind **internationale (Hermann-Mauguin-)Notation**, die Standardnamen der Kristallografen für diese Gruppen. Wie man sie liest (was jeder Buchstabe und jede Zahl bedeutet), wie sich Kurz- und Vollform zueinander verhalten, und ein herunterladbares Exemplar der klassischen Referenztafel findest du unter **[Die Symmetrienotation lesen](symmetry-notation)**.

## Wie die Gruppen ausgeliefert werden

Locus gibt dir jede Gruppe als fertige **Cluster-Voreinstellung** — ein in sich geschlossenes Bündel von Konstruktionsschritten, das du in deinen Knotengraphen fallen lässt. Die Voreinstellungen sind mit der Standard-Kurzschrift benannt: `p1`, `p2`, `pm`, `pg`, `cm`, `pmm`, `pmg`, `pgg`, `cmm`, `p4`, `p4g`, `p4m`, `p3`, `p31m`, `p3m1`, `p6` und `p6m`. Du verdrahtest die Spiegel und Drehungen nicht von Hand — der Cluster trägt das ganze Rezept für die Symmetrie dieser Gruppe.

So benutzt du eine:

1. Durchsuche die Knotenpalette nach der Gruppe, die du willst (zum Beispiel `p4m`), und lass ihren Cluster hineinfallen.
2. Speise ihr dein **Motiv** — die kleine Zeichnung, die du wiederholt haben willst.
3. Lege die Zellgröße fest und wie oft sie sich quer und hoch wiederholt.

Jeder Cluster gibt dir drei Ausgänge:

- **Pattern** — die fertige Kachelung.
- **Domain** — der Fundamentalbereich, die kleinste Region, aus der die Gruppe sich wiederholt.
- **Guides** — die Spiegellinien und Drehzentren, gezeichnet, damit du dein Motiv gegen die tatsächliche Symmetrie der Gruppe positionieren kannst.

## Die vier Gitter

Jede Tapetengruppe ist auf einem zugrunde liegenden **Gitter** aufgebaut — der Form ihrer sich wiederholenden Zelle — und die siebzehn sortieren sich in **vier Gitterfamilien**. Jede Familie hat ihre eigene Seite, mit jeder Gruppe darin als drei Abbildungen gezeigt: die **Kachelungs**-Ansicht (das wiederholte Motiv, mit der eingefärbten Fundamentalbereich-Kachel und den markierten Zellvektoren `V1`/`V2` und einer Legende dessen, was der Cluster erzeugt), der **Cluster-Knoten** der Gruppe, und die **Symmetrieelemente**-Ansicht in Standard-internationaler Notation (Spiegellinien als Doppellinien, Gleitlinien gestrichelt, und Drehzentren als Sechseck = 6-fach, Quadrat = 4-fach, Dreieck = 3-fach, Raute = 2-fach). Die Kachelung und ihre eingefärbte Domäne sind die **Pattern**-/**Domain**-Ausgänge; die Notation ist der **Guides**-Ausgang.

- **[Schiefes Gitter](oblique-lattice)** — `p1`, `p2`. Eine allgemeine Parallelogramm-Zelle; nur Translationen und Halbdrehungen, keine Spiegel oder Gleitungen.
- **[Rechteckiges Gitter](rectangular-lattice)** — `pm`, `pg`, `pmm`, `pmg`, `pgg`, plus das zentriert-rechteckige (rhombische) `cm` und `cmm`. Spiegel- und Gleitlinien entlang der Zellkanten.
- **[Quadratisches Gitter](square-lattice)** — `p4`, `p4m`, `p4g`. 4-fach-Drehungen, mit oder ohne Spiegel.
- **[Hexagonales Gitter](hexagonal-lattice)** — `p3`, `p3m1`, `p31m`, `p6`, `p6m`. 3- und 6-fach-Drehungen, mit Spiegeln in den beiden Spiegel-Gruppen.

## Die „Upright"-Option

Neun der Gruppen sitzen auf einem schiefen oder hexagonalen Raster, was bedeutet, dass der fertige Musterblock als schiefes Parallelogramm statt als ordentliches Rechteck herauskommen kann. Für diese Gruppen — `p1`, `p2`, `cm`, `cmm`, `p3`, `p6`, `p3m1`, `p31m`, `p6m` — legt der Cluster einen **Upright**-Schalter offen, der das Ergebnis in einen achsenausgerichteten Block entzerrt, leichter anzuordnen, zuzuschneiden und zu exportieren. Die acht immer-rechteckigen Gruppen brauchen ihn nicht, also zeigen sie die Option nicht.

> [!NOTE]
> Upright einzuschalten quadriert nur das Pattern. Die Domain- und Guides-Überlagerungen behalten ihre ursprüngliche Ausrichtung, also sei nicht überrascht, wenn diese Hilfslinien schräg zu einem quadrierten Muster stehen.

## Einen abgelegten Cluster aktualisieren

Wenn du einen Cluster in deinen Knotengraphen fallen lässt, bringt er seine eigene **eingebettete Kopie** des Rezepts mit. Das macht deine Datei in sich geschlossen — aber es bedeutet auch, dass ein abgelegter Cluster eine Momentaufnahme ist. Wenn die Voreinstellung später verbessert wird, ändert sich ein bereits platzierter Cluster nicht von selbst. Um eine aktualisierte Version zu bekommen, **lass eine frische Kopie erneut** aus der Palette fallen.

> [!CAUTION]
> **Gegen den Build prüfen**
> Die Tapetengruppen hier funktionieren über die mitgelieferten Cluster-Voreinstellungen — dieser Weg ist real, und alle 17 Gruppen sind abgedeckt. Eine separate, dedizierte eingebaute Symmetrie-Engine (ein polierterer, Ein-Klick-Weg, um Gruppen zu wechseln) befindet sich noch in Entwicklung. Behandle die Cluster als den aktuellen Arbeitsweg, und prüfe deinen Build, bevor du annimmst, dass eine eigenständige Engine vorhanden ist.

## Verwandte Themen

- [Die Symmetrienotation lesen](symmetry-notation) — wie man die Gruppencodes liest, und die klassische Referenztafel.
- [Cluster](clusters) — wie sich Cluster-Voreinstellungen im Knotengraphen verhalten.
