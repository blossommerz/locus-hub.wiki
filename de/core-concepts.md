<!-- breadcrumb -->
[Home](Home) › Grundkonzepte

‹ Zurück: [Lizenzierung & Aktivierung](licensing) | Weiter: [Rundgang durch die Oberfläche](interface-tour) ›

# Erste Schritte

<!-- /breadcrumb -->

# Grundkonzepte

*Die Ideen, die der Rest des Handbuchs voraussetzt — Konstruktion vs. Knotengraph, exakte Geometrie, Assoziativität und das Zirkel-und-Lineal-Gesetz.*

Eine Handvoll Ideen zieht sich durch alles in Locus. Sie einmal zu verstehen macht den
Rest des Handbuchs verständlich.

## Konstruktion vs. Knotengraph

Locus hat **zwei Wege, Geometrie zu erzeugen**, und sie ergänzen sich:

- **Konstruktion** (Modellierfenster) — du baust Objekte von Hand, jedes relativ zu
  anderen definiert: ein Mittelpunkt *von* zwei Punkten, eine Tangente *an* einen Kreis, ein
  Schnittpunkt *von* zwei Linien. Es ist direkt und visuell.
- **Knotengraph** (Knotenfenster) — du beschreibst Geometrie als einen Datenfluss durch Knoten.
  Es ist parametrisch und wiederholbar: ein Schieberegler kann hundert Kopien antreiben.

Keines ersetzt das andere. Typischerweise **zeichnest du ein Motiv durch Konstruktion** und
**wiederholst und variierst es dann im Knotengraphen**.

<p align="center"><a href="../images/de/diagrams/two-ways.png"><img src="../images/de/diagrams/two-ways.png" width="100%" alt="Zwei Bilder nebeneinander. Links, das Modellierfenster: eine Zirkel-und-Lineal-Konstruktion — Punkte A und B, das Segment zwischen ihnen, zwei sich kreuzende Zirkelbögen und die Mittelsenkrechte durch ihren Mittelpunkt, von Hand gebaut. Rechts, das Knotenfenster: ein kleiner Knotengraph, ein Segment-Knoten verdrahtet in einen Drehen-Knoten, der Geometrie als Datenfluss beschreibt."></a></p>

## Farbe zeigt dir den Typ

Locus farbcodiert jede **Art von Daten**, und dieselbe Farbe bedeutet denselben Typ
*überall, wo du hinschaust* — sodass, sobald die Palette klickt, du die ganze Oberfläche auf
einen Blick lesen kannst.

Es beginnt in den **Menüs**. Das Symbol eines Werkzeugs ist eingefärbt nach dem, was es *erzeugt*: Punkt-Werkzeuge
sind blau, Kurven-Werkzeuge (Segmente, Linien, Kreise) sind grün, und die Regions-Werkzeuge (die
Booleschen Operationen) sind orange.

<p align="center"><a href="../images/de/diagrams/colour-menus.png"><img src="../images/de/diagrams/colour-menus.png" width="80%" alt="Zwei geöffnete Menüs. In Zeichnen haben die Werkzeuge Punkt und Mittelpunkt blaue Symbole (sie erzeugen Punkte), während Segment, Kreis und Rechteck grün sind (sie erzeugen Kurven). In Kombinieren sind Vereinigung, Schneiden, Differenz und Füllung alle orange (sie erzeugen Regionen)."></a></p>

Wähle ein Werkzeug, und diese Farbe zieht sich direkt durch. Der **Knoten**, den es erzeugt, trägt die
Farbe auf seiner **Kopfzeile**; sein Ausgangs-**Sockel** hat dieselbe Farbe; und jedes **Kabel**,
das von ihm ausgeht, wird in dieser Farbe gezeichnet.

<p align="center"><a href="../images/de/diagrams/colour-headers.png"><img src="../images/de/diagrams/colour-headers.png" width="88%" alt="Drei Mini-Knoten. Ein Punkt-Knoten hat eine blaue Kopfzeile, einen blauen runden Ausgangs-Sockel und ein blaues Kabel; ein Segment-Knoten ist grün mit einem grünen dreieckigen Sockel und grünem Kabel; ein Vereinigung-Knoten ist orange mit einem quadratischen Sockel und orangem Kabel — dieselbe Farbe auf Kopfzeile, Sockel und Kabel in jedem Fall."></a></p>

Eine grüne Kopfzeile, ein grüner Sockel und ein grünes Kabel sagen also alle dasselbe:
*das ist eine Kurve*. Sockel fügen der Farbe eine **Form** hinzu — ein farbenblind-sicheres
Backup — sodass du Typen weiterhin unterscheiden kannst, ohne dich allein auf Farbe zu verlassen. Siehe die
vollständige Palette unter [Datentypen](data-types), und wie Kabel zu lesen sind unter
[Sockel & Kabel](sockets-and-wires).

## Alles ist assoziativ

Objekte erinnern sich, wie sie definiert wurden. Eine Mittelsenkrechte *weiß*, dass sie ein
bestimmtes Segment halbiert; bewege das Segment, und die Mittelsenkrechte bewegt sich mit. Im Knotengraphen
lässt eine Änderung an einem vorgelagerten Wert alles Nachgelagerte neu auswerten. Du bearbeitest selten Geometrie direkt —
du bearbeitest die **Definitionen**, und die Geometrie folgt.

## Exakte Linien und Bögen

Alle Geometrie ist **analytisch** — echte Linien und Bögen mit exakter Mathematik dahinter, nicht
Polylinien, die vorgeben, Kurven zu sein. Der Boolesche Kern (Vereinigung / Schnittmenge / Differenz)
liefert **echte Bögen**, sodass Pfade glatt bleiben und Ecken bei jedem Zoom sauber aufeinandertreffen.

## Das Zirkel-und-Lineal-Gesetz

Die Modellier-Zeichenfläche folgt einem Gestaltungsgesetz:

> Nichts in der Konstruktion, was **Zirkel und Lineal** nicht könnten.

Kein Eintippen eines Winkels, kein Winkelmesser, keine numerisch platzierten Scheitel. Das ist eine
bewusste Einschränkung, die Konstruktionen ehrlich hält und, für Musterarbeit, exakt.

> [!NOTE]
> **Der Knotengraph ist eine parametrische Schicht**
> Das Zirkel-und-Lineal-Gesetz regiert die **Konstruktions**-Zeichenfläche. Der **Knoten**-
> Knotengraph ist eine parametrische Schicht, die absichtlich weiter geht — Versätze, Boolesche Operationen,
> beliebige Winkeldrehung und Anordnungen, Raster, bildgesteuerte Felder. Stell dir die Zeichenfläche
> als die reine Konstruktion vor und den Knotengraphen als die Maschine, die sie wiederholt und variiert.

## Einheiten

Locus arbeitet intern in Millimetern — der realen Größe des fertigen Stücks.
Wo Maße auftauchen, sind sie in diesem realen Maßstab.

## Die Brücke

<p align="center"><a href="../images/de/diagrams/realize-reference-bridge.png"><img src="../images/de/diagrams/realize-reference-bridge.png" width="100%" alt="Datenfluss über die Modellieren-|-Knoten-Grenze: ein gezeichnetes Objekt im Modellierfenster wird von einem Referenz-Knoten in den Knotengraphen gezogen (ein live Zeiger, Modell → Knotengraph), fließt durch Knoten-Operationen und erreicht einen Realisieren-Knoten, dessen Ausgabe zurück ins Modell geschickt wird als realisierte Geometrie, die der Knotengraph verwaltet (Knotengraph → Modell). Referenz und Realisieren sind die zwei entgegengesetzt gerichteten Brücken zwischen den Fenstern."></a></p>

Die beiden Fenster tauschen Geometrie über zwei Knoten aus:

- **Referenz** nimmt ein Modell-Objekt und speist es *in* den Knotengraphen.
- **Realisieren** nimmt die Geometrie des Knotengraphen und macht sie im Modell *real*.

Alles, was du baust, fließt letztlich über diese Brücke. Siehe
**[Brücke zwischen Modellieren & Knoten](realize)**.

## Verwandt

- [Community & Support](community) — Fragen stellen, deine Arbeit zeigen und eine Lizenz bekommen.
