<!-- breadcrumb -->
[Home](Home) › Objekte auswählen

‹ Zurück: [Einschränken mit Shift](constrain) | Weiter: [Transformationswerkzeuge](transform-tools) ›

# Modellieren — Bearbeiten

<!-- /breadcrumb -->

# Objekte auswählen

*Klicken, Umschalt-Klicken und Auswahlrahmen ziehen, um Geometrie auszuwählen, plus intelligente Befehle, die freie Punkte, Wurzeln und Außenkanten für dich auswählen.*

## Grundlegende Auswahl

Klicke einen beliebigen Punkt, eine Kante oder Form an, um sie auszuwählen. Was du wählst,
leuchtet auf, damit du genau siehst, worauf der nächste Befehl wirken wird.

- **Klick** — ein einzelnes Objekt auswählen, ersetzt, was zuvor ausgewählt war.
- **Umschalt-Klick** — zur aktuellen Auswahl hinzufügen (oder daraus entfernen), sodass du
  eine Menge von Objekten Stück für Stück aufbauen kannst.
- **Auswahlrahmen ziehen** — auf leerer Fläche drücken und einen Rahmen ziehen, um mehrere
  Objekte auf einmal auszuwählen.

Der Auswahlrahmen verhält sich unterschiedlich, je nachdem, in welche Richtung du ziehst:

- **Nach rechts ziehen** (Fenster-Auswahl, gezeigt als durchgezogener Rahmen) — wählt nur
  Objekte, die **vollständig innerhalb** des Rahmens liegen.
- **Nach links ziehen** (Kreuzungs-Auswahl, gezeigt als gestrichelter Rahmen) — wählt jedes
  Objekt, das der Rahmen **berührt**, auch teilweise.

<p align="center"><a href="../images/de/diagrams/node-draw-select-effect.png"><img src="../images/de/diagrams/node-draw-select-effect.png" width="100%" alt="Auswahlrahmen: ein durchgezogener blauer Fensterrahmen (von links nach rechts gezogen) erfasst nur vollständig umschlossene Objekte, gegenüber einem grünen gestrichelten Kreuzungsrahmen (von rechts nach links gezogen), der alles erfasst, was er berührt."></a></p>

> [!TIP]
> Benutze einen rechtsgerichteten Fensterzug, wenn du nur die vollständig umschlossenen Dinge willst, und
> einen linksgerichteten Kreuzungszug, wenn du alles einsammeln willst, was ein loser Rahmen
> streift.

### Gesperrte Objekte werden übersprungen

Ein gesperrtes Objekt kann auf der Leinwand nicht ausgewählt werden. Es anzuklicken, mit einem
Auswahlrahmen darüber zu ziehen, und Alles auswählen gehen alle daran vorbei, sodass ein gesperrter Hintergrund oder ein
Referenzobjekt nie in eine Auswahl gerät, die du nicht meintest. Um es zurückzuholen, entsperre
es in seiner Zeile im [Ebenen-Bedienfeld](layers-panel#locking-objects).

## Intelligente Auswahlbefehle

Über das Klicken hinaus kann Locus eine sinnvolle Auswahl für dich erarbeiten. Diese leben in
dem Auswählen-Menü und der Befehlspalette.

### Freie Punkte auswählen

Wählt jeden freien Punkt in deiner Konstruktion aus — die von Hand platzierten Kontrollpunkte,
die du tatsächlich ziehen kannst. Es überspringt absichtlich Punkte, die durch ihre Rolle
festgelegt sind: von einem Knoten verwaltete Punkte, abgeleitete Punkte (wie ein Schnittpunkt oder ein Punkt,
der auf einer Kurve gleitet), und Punkte, die einem anderen Objekt gehören (importierte SVG-Eckpunkte,
Referenzbild-Griffe und dergleichen). Versteckte freie Punkte sind ebenfalls eingeschlossen.

Der übliche Grund, es auszuführen: alle deine freien Punkte auf einmal greifen, dann skalieren, um
eine ganze Konstruktion in einem einzigen Zug in der Größe zu ändern.

<p align="center"><a href="../images/de/diagrams/node-select-free-points-effect.png"><img src="../images/de/diagrams/node-select-free-points-effect.png" width="60%" alt="Ein aus drei freien Punkten gebautes Dreieck, das Freie Punkte auswählen erfasst (blau); ein abgeleiteter Punkt darin bleibt grau und wird übersprungen, weil seine Position von anderen Objekten gesteuert wird."></a></p>

### Wurzeln auswählen

Startet von einer Auswahl aus, und dies geht durch die Historie jedes Objekts zurück, um seine
**Wurzeln** zu finden — die grundlegenden Teile, auf denen alles andere aufgebaut ist. Zwei Arten
zählen als Wurzeln: deine von Hand platzierten freien Punkte, und jedes Objekt, das direkt auf
importierter SVG-Geometrie ruht (die Teile, die du anvisieren würdest, um eine Konstruktion frei von
ihrem SVG zu schneiden). Die SVG-Eckpunkte selbst werden als Boden behandelt und nie
ausgewählt.

Wo Freie Punkte auswählen jeden freien Punkt zum Skalieren erfasst, erfasst Wurzeln auswählen
nur die Wurzeln, die vom Teilbaum aus erreichbar sind, mit dem du gestartet hast.

<p align="center"><a href="../images/de/diagrams/selection-roots.png"><img src="../images/de/diagrams/selection-roots.png" width="80%" alt="Eine Konstruktion, die ein Quadrat aus zwei freien Punkten A und B baut — ein großer Kreis und senkrechte Linien ergeben die berechneten Punkte C, D und E (blau). Ein kleinerer Kreis c2 (gold, die Auswahl) sitzt am Ende dieser Kette. Wurzeln auswählen geht die ganze Historie zurück und wählt die einzigen freien Punkte aus, auf denen er ruht, A und B (gold); die berechneten Punkte werden übersprungen."></a></p>

### Außenkanten auswählen

Ein Knotengraph-Operator, der den **Umfang** eines gekachelten oder angeordneten Feldes findet —
die Umrisskanten am Außenrand, wobei jede geteilte innere Kante ignoriert wird. Er
funktioniert nach jedem Replikator, sodass du den Umriss in der Vorschau sehen oder ihn direkt in
einen Naht-Befehl einspeisen kannst. Siehe [Als Naht markieren](weld-seams) für diesen Folgeschritt.

<p align="center"><a href="../images/de/diagrams/node-select-outer-edges-effect.png"><img src="../images/de/diagrams/node-select-outer-edges-effect.png" width="60%" alt="Ein 2×2-gekacheltes Feld: nur die äußeren Umfangskanten sind grün hervorgehoben, während die geteilten inneren Kanten zwischen benachbarten Kacheln grau bleiben und ignoriert werden."></a></p>

> [!NOTE]
> Die Auswahl bleibt überall synchron. Was auch immer du auf der Leinwand wählst, spiegelt sich
> im Ebenen-Bedienfeld und im Knotengraphen wider, sodass du in der ganzen App immer dieselbe
> Auswahl siehst.
