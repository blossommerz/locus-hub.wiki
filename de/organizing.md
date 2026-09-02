<!-- breadcrumb -->
[Start](Home) › Den Knotengraphen aufgeräumt halten

‹ Vorherige: [Schieberegler & Zahleneingänge](sliders) | Nächste: [Listen & Sammlungen](lists-collections) ›

# Das Knotenfenster

<!-- /breadcrumb -->

# Den Knotengraphen aufgeräumt halten

*Gruppen, Relais, automatisches Layout und andere Werkzeuge für einen lesbaren Knotengraphen.*

Ein Muster-Rezept wächst schnell. Diese Werkzeuge halten einen dichten Knotengraphen lesbar — sie sind alle kosmetisch, keines von ihnen ändert, was dein Muster ergibt.

## Gruppen

Wickle eine Menge Knoten in eine **Gruppe**: eine farbige, beschriftete Box, die hinter ihnen gezeichnet wird und sich um ihre Mitglieder passt. Drücke **⌘G**, um deine Auswahl zu gruppieren, und **⌘⇧G**, um eine Gruppe zu entfernen (unter Windows verwende **Strg**, wo diese Seiten **⌘** zeigen). Färbe sie um oder benenne sie über ihren Beschriftungs-Chip oder das Rechtsklick-Menü um. Gruppen werden mit deiner Datei gespeichert, und das Verschieben einer Gruppe nimmt ihre Mitglieder mit.

> [!NOTE]
> Eine Gruppe hier ist rein ein visueller Hintergrund zum Organisieren der Zeichenfläche. Sie unterscheidet sich von einem Cluster, der Knoten zu einem wiederverwendbaren Knoten zusammenfasst — siehe [Cluster](clusters).

## Relais

Ein **Relais** ist eine kleine Durchleitungskapsel, die ein Kabel umleitet und beschriftet, ohne seinen Wert zu ändern. Doppelklicke ein Kabel, um eines einzuspleißen, dann rechtsklicke es für Einfügen, Umbenennen oder Löschen. Verwende Relais, um einer langen Verbindung einen Namen zu geben oder um sie sauber um andere Knoten herumzuführen.

## Layout aufräumen

<p align="center"><a href="../images/de/diagrams/asanoha-recipe.png"><img src="../images/de/diagrams/asanoha-recipe.png" width="100%" alt="Fünf Stufen von links nach rechts: eine Zirkel-Kreis-Konstruktion mit einem kleinen Dreieck A–E–C; dieses Dreieck nach innen zu einer dünnen Rippe versetzt; das Dreieck zu einer dreizähligen Einheit gedreht; erneut gedreht zu einer sechszähligen Rosette; und die Rosette zu einem durchgehenden Asanoha-Feld gekachelt."></a></p>

<p align="center"><a href="../images/de/diagrams/organizing-before.png"><img src="../images/de/diagrams/organizing-before.png" width="100%" alt="Ein verworrener Knotengraph: Karten überlappend und übereinander gestapelt, kurze Kabel, die sich selbst zurückbiegen, keine klare Flussrichtung."></a></p>

<p align="center"><a href="../images/de/diagrams/organizing-after.png"><img src="../images/de/diagrams/organizing-after.png" width="100%" alt="Derselbe Knotengraph nach Aufräumen: dieselben Karten und Kabel in sauberen Links-nach-rechts-Schichten angeordnet, Quellknoten links, die durch Versatz, Drehen, Segment und Muster: Gerichtet zu einer Vorschau rechts fließen, mit den Kabeln, die sauber zwischen den Schichten verlaufen."></a></p>

Drücke **⌘L**, um den ganzen Knotengraphen automatisch anzuordnen. Locus legt die Knoten in sauberen Links-nach-rechts-Schichten mit großzügigem Abstand an, damit die Kabel Platz zum Atmen haben und sich umeinander herumrouten können. Es ist ein einziger Schritt, sodass ein einzelnes **⌘Z** ihn rückgängig macht, wenn dir das Ergebnis nicht gefällt.

Hier ist, was das an einem echten Rezept wert ist. Der Knotengraph unten baut ein *Asanoha*-Muster (Hanfblatt) — ein Dreieck, versetzt zu einer dünnen Rippe, gedreht zu einer sechszähligen Rosette, dann über die Ebene gekachelt:

*Konstruktion → Versatz → Drehen ×3 → Drehen ×6 → Muster — ein Dutzend oder so Knoten.*

Kein einzelner Schritt ist schwer zu verdrahten. Aber Knoten, die auf die Zeichenfläche fallen, während die Idee Form annimmt — hier ein Schieberegler, dort eine Referenz, wo auch immer Platz ist — häufen sich schnell an. In Eile gebaut und dort belassen, wo es wuchs, sieht dasselbe Rezept so aus:

*Vorher — das in Eile verdrahtete Rezept: Karten überlappend, Kabel, die sich gegenseitig zurückbiegen.*

Ein **⌘L**, und dieselben Knoten und dieselben Kabel fallen in saubere Links-nach-rechts-Schichten:

*Nachher **⌘L** — dieselben Knoten und dieselben Kabel, in sauberen Links-nach-rechts-Schichten.*

## Kabel-Wegpunkte

Du kannst ein Kabel von Hand formen:

- **Alt-Klick** auf ein Kabel, um einen Wegpunkt darauf zu setzen.
- **Ziehe** einen Wegpunkt, um die Kurve neu zu formen; das Kabel fließt glatt durch ihn hindurch.
- Wähle einen Wegpunkt und drücke **Entf**, um ihn zu entfernen.

Bewege einen einzelnen Knoten, und seine Wegpunkte bleiben an Ort und Stelle, während die Enden den Sockeln folgen. Bewege eine ganze Gruppe oder Mehrfachauswahl, und die intern von Hand geführten Kabel reisen mit den Knoten.

## Vorgelagert und nachgelagert auswählen

Um einen ganzen Zweig zu greifen, verwende **⌘U**, um alles hinzuzufügen, was in deine Auswahl *hineinfließt* (vorgelagert), und **⌘⇧U**, um alles hinzuzufügen, was *von ihr abhängt* (nachgelagert). Beide sind auch im Rechtsklick-Menü eines Knotens. Praktisch, um ein Teilrezept vor dem Gruppieren oder Verschieben auszuwählen.

## Ein Bündel Kabel mit dem Auswahlrahmen fassen

Ziehe einen Auswahlrahmen über den Knotengraphen, und normalerweise fegst du Knoten zusammen. Aber wenn die Box **überhaupt keinen Knoten** fängt, wählt sie stattdessen die **Kabel** aus, die sie kreuzt — sodass du ein loses Bündel Verbindungen in einem Zug lassoieren und löschen kannst, ohne jedes einzelne aufzuspüren. Beginne den Zug auf leerer Zeichenfläche, ziehe die Box nur über die Kabel, die du willst, und drücke **Entf**, um sie zu durchtrennen.

## Einen Knoten sperren

Rechtsklicke einen Knoten und wähle **Sperren**, um ihn an Ort und Stelle festzuhalten. Ein gesperrter Knoten kann nicht verschoben oder bearbeitet werden, sodass ein Teil des Graphen, den du fertiggestellt hast, an Ort und Stelle bleibt, während du drumherum arbeitest.

Sperren ist **abhängigkeitsbewusst und reicht bis ins Modell hinein**: Das Sperren eines Knotens sperrt auch die Modellobjekte, die dieser Knoten über eine Referenz antreibt. Während der Knoten gesperrt ist, können diese Objekte nicht auf der Zeichenfläche unter ihm weg bewegt oder bearbeitet werden — das Rezept und die Geometrie, die es erzeugt, bleiben im Gleichschritt. Entsperre den Knoten, und sie sind wieder frei.

## Rückgängig für den Knotengraphen

Der Knoteneditor führt seine **eigene** Rückgängig-Historie, getrennt von der des Modells — bis zu 100 Schritte. Ein ganzer Zug oder eine Bearbeitung zählt als ein einziger Schritt, und jede Art von Änderung ist abgedeckt: Hinzufügen, Löschen, Verdrahten, Wert bearbeiten, Gruppieren und Wegpunkte umformen. Verwende **⌘Z** zum Rückgängigmachen und **⌘⇧Z** zum Wiederholen, während der Bereich Knoten aktiv ist.

## Einen Knoten deaktivieren

Rechtsklicke einen Knoten und wähle **Deaktivieren**, um ihn zu umgehen, ohne ihn zu löschen. Ein deaktivierter Knoten wird grau mit gestricheltem Rand und leitet seinen Eingang einfach direkt an seinen Ausgang weiter, als wäre er nicht da — großartig, um ein Muster mit und ohne einen Schritt zu vergleichen. Rechtsklicke erneut und wähle **Aktivieren**, um ihn wieder einzuschalten.

> [!TIP]
> Knoten, die mehrere Eingänge nehmen — wie die Boolean-Operationen — leiten alle davon durch, wenn deaktiviert, sodass das Umgehen eines einzelnen niemals still einen Teil deiner Geometrie fallen lässt.

## Einen Knoten trennen

**Trennen** zieht einen Knoten aus einem Kabel heraus, ohne ihn zu löschen: was auch immer den ersten Eingang des Knotens speist, wird direkt mit den Zielen seines ersten Ausgangs verbunden, sodass sich der Fluss schließt, als wäre der Knoten zur Seite getreten. Es ist genau die Umkehrung des Ablegens eines Knotens auf ein Kabel. Du findest es im Rechtsklick-Menü eines Knotens, neben Deaktivieren.

Trennen behält den Knoten — es löst ihn nur vom Durchleitungspfad ab und lässt ihn auf der Zeichenfläche, um ihn auf ein anderes Kabel zu ziehen, statt ihn neu aufzubauen. Eine Quelle, die in einen seiner *anderen* Eingänge verdrahtet ist (ein Schieberegler an Versatz' Distanz, sagen wir), reist mit ihm. Und die Wiederverbindung ist typgeprüft wie ein von Hand gezeichnetes Kabel: Wenn Eingang und Ausgang des Knotens unterschiedliche Typen haben — Länge nimmt Geometrie und gibt eine Zahl —, bleiben seine Nachbarn unverbunden, statt falsch verdrahtet zu werden.
