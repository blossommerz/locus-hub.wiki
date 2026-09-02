<!-- breadcrumb -->
[Home](Home) › Duplizieren, Ablösen & Besitz

‹ Zurück: [Transformationswerkzeuge](transform-tools) | Weiter: [Regionen & Boolesche Operationen](regions-booleans) ›

# Modellieren — Bearbeiten

<!-- /breadcrumb -->

# Duplizieren, Ablösen & Besitz

*Eine unabhängige Kopie erstellen, ein Objekt von seiner Konstruktion loslösen und verstehen, welche Objekte welchen gehören.*

## Duplizieren

**Duplizieren** (Bearbeiten-Menü, oder ⌘D — Strg+D unter Windows) erstellt einen **unabhängigen Klon** des
ausgewählten Objekts oder der ausgewählten Gruppe. Die Kopie ist eine eigenständige Sache: Sie trägt
ihre eigenen Randkanten, statt sie mit dem Original zu teilen — das Bearbeiten einer Kachel oder das
Hinzufügen einer Naht ändert also nicht mehr ihre Kopie, und das Löschen einer Kachel lässt nur ihre
eigenen Kanten fallen.

Die Kopie ruht weiterhin auf denselben zugrunde liegenden Punkten wie das Original — sie landet also
auf demselben Gitter — aber alles, was sie zu einem eigenständigen Objekt macht, wird geklont. Das
Ergebnis ist eine saubere oberste Ebene und ein einfaches, vorhersehbares Löschen.

<p align="center"><a href="../images/de/diagrams/duplicate-result.png"><img src="../images/de/diagrams/duplicate-result.png" width="100%" alt="Links, das Modell: ein Dreieck auf den Punkten A, B, C und seine unabhängige Kopie, darunter versetzt auf neuen Punkten D, E, F. Rechts, das Ebenen-Bedienfeld: zwei Dreieck-Regionen auf oberster Ebene — die ursprüngliche verschachtelt auf den Punkten A, B, C, die Kopie verschachtelt auf brandneuen Punkten D, E, F, sodass zu sehen ist, dass die Kopie auf ihren eigenen Punkten aufgebaut ist."></a></p>

> [!NOTE]
> Weil ein Duplikat seine eigenen Kanten hat, wandern Änderungen pro Kante nicht zwischen einem
> Objekt und seiner Kopie. Wenn die beiden im Gleichschritt bleiben sollen, transformiere stattdessen
> das Original — siehe [Transformationswerkzeuge](transform-tools).

### Ein reines Objekt vs. eine Gruppe

Duplizieren behandelt die zwei Fälle etwas unterschiedlich:

- Ein **reines Objekt** (ein einzelner Kreis, eine Region, ein Segment — keine Gruppe) wird **vollständig
  unabhängig** kopiert. Auch seine definierenden Punkte werden tiefkopiert, und die ganze Kopie wird um
  einen kleinen, bildschirmkonstanten Schritt vom Original weggerückt — also eine freistehende
  Verschiebung, die du überallhin bewegen kannst, ohne die Quelle zu berühren.
- Eine **Gruppe** wird auf **dieselben zugrunde liegenden Punkte** wie das Original kopiert — sie landet
  auf demselben Gitter —, sodass die beiden am gemeinsamen Punktraster ausgerichtet bleiben.

Beide sind gegenüber der kopierten Geometrie schreibgeschützt, sodass Duplizieren nie einen bestehenden
Cluster oder ein Gitter stört.

## Ablösen

**Ablösen** trennt ein Objekt von seiner **Konstruktionsabstammung** — der Kette aus Punkten und
Schritten, aus der es gebaut wurde. Es kopiert die benötigten definierenden Punkte in frische freie
Punkte, sodass das ursprüngliche Gerüst gelöscht werden kann, ohne das Objekt mitzunehmen. So hebst
du eine Form von der Geometrie ab, auf der sie konstruiert wurde (zum Beispiel eine Konstruktion, die
auf einem importierten SVG ruht) und lässt sie eigenständig bestehen.

<p align="center"><a href="../images/de/diagrams/detach-result.png"><img src="../images/de/diagrams/detach-result.png" width="100%" alt="Links, das Modell: ein Dreieck, dessen Eckpunkte jetzt Zieh-Pfeile zeigen — frei beweglich. Rechts, das Ebenen-Bedienfeld vorher und nachher: vorher sind die drei Punkte des Dreiecks berechnet (von seiner Konstruktion angetrieben); nach Ablösen steht dasselbe Dreieck auf drei frischen, eigenen freien Punkten D, E, F."></a></p>

Ablösen geht behutsam mit geteilter Geometrie um: Wird ein Punkt oder eine Kante auch außerhalb deiner
Auswahl verwendet, kopiert es dieses Stück, statt den Nachbarn mitzuziehen. Das Ablösen einer Kachel
stört nie eine benachbarte Zwillingskachel.

## Objektbesitz, in einfachen Worten

Objekte in Locus können andere Objekte **besitzen**. Ein besessenes Objekt verschachtelt sich unter
seinem Besitzer im Ebenen-Bedienfeld, reist mit ihm mit und wird entfernt, wenn sein Besitzer entfernt
wird. Eine Region etwa besitzt ihre eigenen Randkanten — sie gehören ihr, leben unter ihr und
verschwinden mit ihr.

- **Unabhängige** Objekte sind die, die du direkt erstellt hast. Sie sitzen auf oberster Ebene und
  stehen für sich.
- **Besessene** Objekte gehören einem übergeordneten Element und verschachteln sich darunter.

Duplizieren und Ablösen drehen sich beide um Besitz: Duplizieren gibt einer Kopie **eigene** Kanten
(statt sie zu teilen), und Ablösen befreit ein Objekt von dem, worauf es gebaut wurde, sodass es
unabhängig wird.

## Ablösen vs. Backen

Das klingt ähnlich, durchtrennt aber unterschiedliche Verbindungen:

- **Ablösen** trennt ein Objekt von seiner **Konstruktion** — den Punkten und Schritten, aus denen es
  gezeichnet wurde.
- **Backen** trennt ein Ergebnis vom **Knotengraphen** — es verwandelt von Knoten erzeugte Geometrie in
  freie, von Hand bearbeitbare Konstruktionsgeometrie.

Kommt dein Objekt aus dem Knotengraphen und willst du es von Hand bearbeiten, ist das Backen, nicht
Ablösen. Siehe [Backen](bake).
