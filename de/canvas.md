<!-- breadcrumb -->
[Home](Home) › Grundlagen der Zeichenfläche

‹ Zurück: [Dein erstes Muster](first-pattern) | Weiter: [Punkte](points) ›

# Modellieren — Zeichnen

<!-- /breadcrumb -->

# Sich auf der Zeichenfläche bewegen

*Schwenken, zoomen, Raster und Achsen umschalten, beim Zeichnen einrasten und Objekte im Modellierfenster auswählen.*

Das Modellierfenster ist der Ort, an dem du Geometrie zeichnest und bearbeitest. Es zeigt eine live Zeichenfläche mit einem Hintergrundraster und einem Achsenpaar durch den Ursprung. Alles, was du baust, bleibt bearbeitbar — deshalb ist das Bewegen und saubere Auswählen die Grundlage für alles Weitere.

## Schwenken und Zoomen

Um die Ansicht zu bewegen, ziehe mit der mittleren Maustaste. Das schwenkt die Zeichenfläche, ohne deine Zeichnung oder deine Auswahl zu stören, sodass du jederzeit darauf zurückgreifen kannst — sogar mitten beim Setzen eines Punktes.

Das Scrollrad zoomt, und zwar **zum Cursor hin**: zeige auf das Detail, das du untersuchen willst, und rolle hinein, dann bleibt diese Stelle unter deinem Zeiger, während die Ansicht größer wird. Rolle andersherum, um wieder herauszuzoomen. Weil der Zoom dem Cursor folgt, musst du selten schwenken und zoomen als getrennte Schritte ausführen — zielen, dann zoomen. Der Zoom geht tief — bis zu 800× — sodass du im feinsten Detail arbeiten kannst, ohne dass die Geometrie an Präzision verliert.

Das Fenster ist mittig geteilt, mit der Modellierfläche links und dem Knoteneditor rechts. Der Trenner dazwischen ist ziehbar: fasse ihn an und schiebe ihn, um einer Seite mehr Platz zu geben. Beide Zeichenflächen passen ihren Inhalt live an, während du ziehst — praktisch, wenn du einen Entwurf für einen Screenshot einrahmen willst.

## Das Raster und die Achsen

Der Hintergrund zeigt ein Weltraum-Raster mit hellen Nebenlinien und betonten Hauptlinien, dazu die beiden Achsen durch den Ursprung — die X-Achse ist ein gedämpftes Rot, die Y-Achse ein gedämpftes Grün. Das Raster ist **adaptiv und einheitenbewusst**: sein Abstand folgt denselben ordentlichen 1-/2-/5-Schritten wie die Lineale, in deiner aktuellen Anzeigeeinheit (mm, in, ft oder m), sodass eine Rasterlinie immer auf einer runden Zahl landet. Beim Hineinzoomen unterteilt es sich in einen feineren Schritt, beim Herauszoomen wird es gröber, und die Rasterlinien fluchten exakt mit den Lineal-Markierungen — sodass das Raster bei jedem Zoom zugleich als echtes Lineal dient.

> [!NOTE]
> Raster und Achsen sind nur Referenzhilfen. Sie erscheinen nie in Exporten und beeinflussen nie deine Geometrie.

## Schematischer Modus

<p align="center"><a href="../images/de/diagrams/schematic-mode.png"><img src="../images/de/diagrams/schematic-mode.png" width="72%" alt="Dieselbe Rosette zweimal gezeigt. Links im Normalmodus: gefüllte Regionen, farbige Konturen unterschiedlicher Stärke und ein gestrichelter Hilfskreis. Rechts im schematischen Modus: jede gefüllte Form in ein flaches, hellgraues Grau getaucht, jede Kante auf eine einzige dünne schwarze Haarlinie konstanter Breite reduziert, Striche verschwunden — die Zeichnung liest sich als schlichte graue Platzhalter mit klaren Umrissen."></a></p>

Der **schematische Modus** (Ansicht ▸ Schematisch, **⌘Y**) reduziert die Zeichnung auf ein vereinfachtes Schema — gefüllte Formen werden zu flachen grauen Platzhaltern mit klaren Haarlinien-Kanten, sodass du *Struktur* statt Stilierung liest. Solange er aktiv ist:

- **Graue Platzhalterfüllungen.** Jede gefüllte Form wird in ein flaches, helles, neutrales Grau getaucht — ihre eigene Füllung und Farbe beiseitegelegt — sodass Vollformen als schlichte gefüllte Blöcke lesen, nicht als gestaltete Kunstwerke.
- **Eine konstante Haarlinie.** Jede Kante wird zu einer einzigen dünnen Linie derselben Breite, unabhängig vom gespeicherten Gewicht des Objekts *und* der Zoomstufe — sodass eine 0,13-mm-Feder und eine 2-mm-Feder identisch aussehen und nichts beim Hineinzoomen dicker wird.
- **Keine Striche.** Gestrichelte Stile werden durchgezogen gezeichnet; im schematischen Modus geht es um die Form, nicht ihre Dekoration.
- **Liest sich gegen das Thema.** Die Haarlinie ist schwarz auf heller Zeichenfläche und weiß auf dunkler, und Geist-Vorschauen werden schlicht grau — sodass sie sich immer abhebt.

Die Auswahl färbt eine Linie weiterhin um, sodass du bei aktiviertem schematischem Modus wie gewohnt auswählen und bearbeiten kannst. Es ist eine *Ansicht* — sie ändert nichts an deiner Geometrie oder deinen Stilen, und ihn wieder auszuschalten stellt jede Füllung, jedes Gewicht und jeden Strich exakt wieder her.

## Einrasten beim Zeichnen

<p align="center"><a href="../images/de/diagrams/node-edit-snap-points-effect.png"><img src="../images/de/diagrams/node-edit-snap-points-effect.png" width="33%" alt="An Punkten einrasten: ein orangefarbener Punkt markiert, wo der neue Punkt auf einem bestehenden Punkt landen wird"></a><a href="../images/de/diagrams/node-edit-snap-intersections-effect.png"><img src="../images/de/diagrams/node-edit-snap-intersections-effect.png" width="33%" alt="An Schnittpunkten einrasten: ein blaues Fadenkreuz dort, wo sich zwei Objekte kreuzen"></a><a href="../images/de/diagrams/node-edit-snap-objects-effect.png"><img src="../images/de/diagrams/node-edit-snap-objects-effect.png" width="33%" alt="An Objekten einrasten: ein grüner Ring bindet den Punkt als Gleiter an das darunterliegende Objekt"></a></p>

Während ein punktsetzendes Werkzeug aktiv ist, beobachtet die Zeichenfläche, wo dein Cursor landet, und zeigt eine Vorschau der klügsten Stelle zum Ablegen des Punktes. Du siehst eines von drei Signalen, in der Reihenfolge, die der Klick bevorzugt:

- Ein **oranger Punkt** bedeutet, dass der Punkt auf einem bestehenden Punkt einrastet.
- Ein **blaues Fadenkreuz** bedeutet, dass der Punkt genau auf einer Kreuzung zweier Objekte landet und sich an beide bindet — sodass er auf dem Schnittpunkt bleibt, wenn sich eines der Objekte bewegt.
- Ein **grüner Ring** bedeutet, dass der Punkt sich als Gleiter an das darunterliegende Objekt bindet und sich nur entlang dieses Objekts bewegen kann.

Trifft nichts davon zu, bekommst du einen einfachen freien Punkt. Der Schnittpunkt wird immer gegenüber einem Gleiter bevorzugt, sodass eine Kreuzung dir zuverlässig einen Schnittpunkt mit zwei Elternobjekten liefert statt eines Punktes, der nur an einem Objekt hängt.

## Objekte auswählen

Ein einfacher Klick wählt ein Objekt aus. Klick in den leeren Raum hebt die Auswahl auf. Die Auswahl ist **geordnet** und unterstützt mehrere Objekte, was bei Werkzeugen wichtig ist, bei denen die Reihenfolge, in der du Dinge auswählst, das Ergebnis verändert (zum Beispiel bei Booleschen Operationen).

Um eine Auswahl aufzubauen, halte Umschalt gedrückt und klicke, um mehr hinzuzufügen, oder halte Befehl (Strg unter Windows), um ein einzelnes Element ein- oder auszuschalten. Wenn mehrere Objekte unter dem Cursor überlappen, erscheint eine kleine Auswahlliste mit jedem Kandidaten — zuerst Punkte, dann andere Objekte, die oberste zuerst — sodass du genau das auswählen kannst, was du meinst, statt zu raten.

### Auswahlrahmen (Marquee)

<p align="center"><a href="../images/de/diagrams/node-draw-select-effect.png"><img src="../images/de/diagrams/node-draw-select-effect.png" width="100%" alt="Auswahlrahmen: eine durchgezogene blaue Fensterbox, die nur vollständig umschlossene Objekte erfasst, gegenüber einer grün gestrichelten Kreuzungsbox, die alles erfasst, was sie berührt"></a></p>

Ziehe über leeren Raum, um einen Rahmen aufzuziehen, und die Zugrichtung legt die Regel fest:

- **Von links nach rechts** ist eine *Fenster*-Auswahl (als durchgezogene blaue Box gezeichnet) — sie erfasst nur Objekte, die vollständig innen liegen.
- **Von rechts nach links** ist eine *Kreuzungs*-Auswahl (als grün gestrichelte Box gezeichnet) — sie erfasst alles, was die Box berührt, auch nur teilweise.

Halte Umschalt beim Ziehen, um den Fang des Auswahlrahmens zu deiner aktuellen Auswahl hinzuzufügen, statt sie zu ersetzen.

> [!TIP]
> Alles, was du auswählst, bleibt hervorgehoben, und ein ausgeblendetes Objekt, das du ausgewählt hast, wird trotzdem angezeigt, damit du siehst, was du ausgewählt hast. Dieselben Objekte auszuwählen ist auch der Ausgangspunkt für die meisten Konstruktionswerkzeuge — siehe [Punkte](points) und [Linien, Strahlen & Segmente](lines).

## Den letzten Befehl wiederholen

**Rechtsklick auf die leere Zeichenfläche**, um das zuletzt verwendete Zeichenwerkzeug erneut zu starten — dieselbe AutoCAD-artige Wiederholung, die du von einem Rechtsklick ohne Auswahl erwartest. Das feuert nur über leerem Raum: Rechtsklick auf ein Objekt öffnet stattdessen dessen eigenes Kontextmenü (ein Maß bietet zum Beispiel an, seinen Typ zu wechseln).

**Eingabetaste (Return/Enter)** macht dasselbe über die Tastatur, und das übersteht auch ein vorheriges Drücken von **Esc** — Locus merkt sich das zuletzt verwendete Zeichenwerkzeug selbst dann, wenn Esc dich zurück zu Auswählen bringt, sodass Eingabetaste es sofort zurückholt. So oder so wird die Wiederholung blockiert, während ein Befehl mitten in einer Geste steckt (eine Mehrfachklick-Auswahl, eine Markierungssitzung, ein teilweise platziertes Maß), damit nie halb gebaute Geometrie zurückbleibt. Die vollständige Tastenübersicht findest du unter [Tastaturkürzel](shortcuts).
