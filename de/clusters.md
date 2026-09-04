<!-- breadcrumb -->
[Home](Home) › Mit Clustern arbeiten

‹ Zurück: [Inspizieren](node-data-box) | Weiter: [Eingang](node-cluster-input) ›

# Cluster

<!-- /breadcrumb -->

<h1><img src="../images/icons/clusters.png" width="60" alt="Cluster-Symbol">&nbsp;&nbsp;&nbsp;Cluster</h1>

*Fasse ein Rezept zu einem wiederverwendbaren Knoten zusammen, den du bearbeiten, speichern und einfügen kannst.*

Ein **Cluster** fasst ein ganzes Teilrezept zu einem einzigen Knoten zusammen. Statt eines Gewirrs aus einem Dutzend Knoten bekommst du einen ordentlichen Knoten mit nur den Sockeln, die zählen — und du kannst ihn über mehrere Entwürfe hinweg wiederverwenden.

## Einen Cluster erstellen

<p align="center"><a href="../images/de/diagrams/cluster-before.png"><img src="../images/de/diagrams/cluster-before.png" width="100%" alt="Ein Knotengraph, der eine Mittelsenkrechte baut: ein Referenzsegment s1 speist Segment zerlegen, dessen Start- und Endpunkte zwei Kreis: Zentrum + Punkt-Knoten speisen; die beiden Kreise speisen Schnittpunkte, deren zwei Punkte von zwei Element-bei-Index-Knoten herausgezogen und von einem Linie-Knoten verbunden werden."></a></p>

<p align="center"><a href="../images/de/diagrams/cluster-after.png"><img src="../images/de/diagrams/cluster-after.png" width="100%" alt="Derselbe Graph nach Auswahl gruppieren: die acht Konstruktionsknoten sind durch eine einzige gestapelte Cluster-Karte mit der Beschriftung Perp Bisector und einem Cluster-Tag ersetzt, die nur einen Segment-Eingang und einen Linie-Ausgang offenlegt, verdrahtet von s1 zu einer Vorschau."></a></p>

Wähle die Knoten aus, die du bündeln willst, und führe **Auswahl gruppieren** aus — aus dem **Cluster-Menü** (Schaltflächen oben im Menü, sowohl in der nativen Menüleiste als auch im In-Fenster-Menü) oder aus der Knotensuche. Locus verpackt sie in einen Cluster-Knoten und behält dabei jede Verbindung zum Rest des Knotengraphen intakt. Um ihn wieder auseinanderzunehmen, wähle den Cluster aus und führe **Auswahl-Gruppierung aufheben** aus — du bekommst die ursprünglichen Knoten zurück, genau wie zuvor verdrahtet.

*Vorher — ein Mittelsenkrechten-Rezept: acht Knoten, die aus einem Segment die Linie machen, die es halbiert.*

*Nach **Auswahl gruppieren** — die acht Knoten fassen sich zu einem **Perp Bisector**-Cluster zusammen, der nur die Sockel zeigt, die zählen: ein **Segment** hinein, eine **Linie** heraus.*

## Innerhalb eines Clusters bearbeiten

<p align="center"><a href="../images/de/diagrams/cluster-inside.png"><img src="../images/de/diagrams/cluster-inside.png" width="100%" alt="Innerhalb des Perp-Bisector-Clusters. Ein Breadcrumb mit Root, dann Perp Bisector sitzt oben links. Die Konstruktion läuft von links nach rechts zwischen zwei Randknoten: einem Segment-Eingang-Knoten links und einem Linie-Ausgang-Knoten rechts, die die Segment- und Linie-Sockel des Clusters deklarieren."></a></p>

**Doppelklicke den Körper eines Clusters**, um hineinzugehen und seine Kind-Knoten direkt zu bearbeiten. Ein Breadcrumb-Pfad (Root ▸ Cluster ▸ …) oben zeigt, wie tief du bist; klicke einen Krümel an oder drücke **Esc**, um wieder herauszuspringen. Cluster können verschachtelt werden, sodass du durch mehrere Ebenen hinabsteigen kannst.

*Innerhalb des Clusters — der Breadcrumb (**Root ▸ Perp Bisector**) zeigt, wo du bist, und bringt dich wieder heraus. Die Knoten **Eingang** und **Ausgang** an beiden Enden deklarieren die Sockel des Clusters.*

Bearbeitungen innerhalb eines Clusters fließen sofort nach außen — dein Muster im Modellfenster aktualisiert sich weiter, während du arbeitest, und Speichern ist auch mitten in der Bearbeitung immer korrekt.

## Eingangs- und Ausgangs-Sockel

Die Sockel eines Clusters kommen von speziellen **Cluster-Eingang**- und **Cluster-Ausgang**-Knoten, die darin leben. Jeder Eingang zieht einen Wert vom Elternteil herein; jeder Ausgang schiebt ein Ergebnis wieder heraus. Füge sie aus der Kategorie Cluster hinzu, während du dich innerhalb eines Clusters befindest, und ihre Reihenfolge von oben nach unten legt die Reihenfolge der Sockel auf der Vorderseite des Clusters fest — ziehe einen nach oben oder unten, um sie neu zu ordnen.

### Inline-bearbeitbare Eingänge

Wenn ein Cluster-Eingang innen eine einfache Zahl speist — eine Anzahl oder die Option Aufrecht unten —, wird sein Sockel **inline-bearbeitbar**: doppelklicke ihn und tippe einen Wert, keine Verdrahtung nötig. Eingänge, die Geometrie tragen, bleiben nur per Kabel, da es für eine Form nichts zu tippen gibt.

## Wiederverwendung über Entwürfe hinweg

Speichere einen fertigen Cluster einmal und füge ihn in jede Datei ein. **Rechtsklicke einen Cluster**, um ihn zu speichern — **In Bibliothek speichern** (in Locus zur Wiederverwendung behalten) oder **In Datei speichern** (zum Teilen herausschreiben). Ein Bibliotheks-Cluster erscheint sowohl in der Knotensuche als **Bibliothek: &lt;Name&gt;** als auch im **Bibliotheks-Flyout des Cluster-Menüs**, das jeden gespeicherten Cluster zum Einfügen bereit auflistet. In der Desktop-App **bleibt** die Bibliothek **über Sitzungen hinweg erhalten**, sodass deine gespeicherten Cluster beim nächsten Öffnen von Locus wieder da sind.

Eingefügte Instanzen sind vollständig eigenständig — das Rezept reist im Cluster mit, sodass eine gespeicherte Datei alles Nötige mitbringt, ohne äußere Abhängigkeit.

### Benutzer vs. Bibliothek

Das Bibliotheks-Flyout des Cluster-Menüs ist in zwei beschriftete Abschnitte geteilt:

- **Benutzer** — Cluster, die du selbst gespeichert hast, oben.
- **Bibliothek** — die eingebauten Cluster, mit denen Locus ausgeliefert wird (die 17 Tapetengruppen-Cluster und ihre `rand`-Varianten, plus die Zirkel-und-Lineal-Konstruktionscluster), darunter.

Ein Abschnitt wird nur angezeigt, wenn er etwas enthält. Speicherst du deinen eigenen Cluster unter einem Namen, der mit einem eingebauten übereinstimmt, überschreibt das den eingebauten nicht — dein Speicherstand wird still als dein eigener behalten (Locus benennt ihn um und fügt bei Bedarf „Kopie" hinzu), sodass ein mitgelieferter Standard nie von einem veralteten Speicherstand überdeckt werden kann und ein Locus-Update eines eingebauten Clusters dich immer erreicht.

## Aufrecht bei Tapetengruppen-Clustern

Die Tapetengruppen-Cluster mit schrägem Gitter — p1, p2, cm, cmm, p3, p6, p3m1, p31m und p6m — legen einen Eingang **Aufrecht** offen. Schalte ihn ein, um den Wiederholblock zu entschrägen, sodass er quadratisch zur Seite sitzt statt dem schiefen oder hexagonalen Gitterwinkel zu folgen. Die acht immer-rechteckigen Gruppen bieten ihn nicht an, da ihr Block schon aufrecht ist.

## Tapetengruppen-Cluster verschweißen ihre Kachelkanten

Jeder Tapetengruppen-Cluster (alle 17 Gruppen, einfach und `rand`) **verschweißt zusammenfallende Kachelkanten standardmäßig** — die Nähte, an denen eine wiederholte Kopie auf die nächste trifft, werden zu einer einzigen Kante aufgelöst, statt als zwei übereinanderliegende Kanten stehen zu bleiben. Das hält einen laser-geschnittenen oder linienbasierten Export sauber: keine doppelten Linien, die zweimal nachgefahren werden müssten, keine Lücke, wo Fließkomma-Rundung einen Haarriss zwischen Kacheln hinterlässt.

Die Verschweißung wird nicht auf der Vorderseite des Clusters angeboten — sie ist am internen Kachelungsknoten gesetzt. Brauchst du die unverschweißten Nähte (etwa um einzelne Kachelkanten auszuwählen und zu prüfen), gehe per Doppelklick in den Cluster hinein und schalte Verschweißen an diesem Knoten direkt aus.

> [!CAUTION]
> **Gegen den Build prüfen**
> Welche Gruppen Aufrecht anbieten, ob Verschweißen standardmäßig aktiviert ist und die genaue Menge verfügbarer Tapetengruppen-Cluster können sich in deiner Version unterscheiden — prüfe, was tatsächlich auf dem Cluster vor dir liegt.

## Cluster vs. Gruppe

Zwei Dinge klingen ähnlich, tun aber verschiedene Dinge:

- Ein **Cluster** ist funktional: er verpackt echte Knoten in einen wiederverwendbaren Knoten mit eigenen Sockeln, bearbeitbar innen und in der Bibliothek speicherbar.
- Eine **Gruppe** ist kosmetisch: ein farbiger Hintergrund, der die Zeichenfläche ordnet, ohne etwas zusammenzufassen. Siehe [Den Knotengraphen aufgeräumt halten](organizing).

## Die Cluster-Knoten Eingang und Ausgang

Innerhalb eines Clusters deklarieren diese beiden Knoten seine Sockel — sie sind nur verfügbar, während du einen Cluster bearbeitest.

<img src="../images/icons/node-cluster-input.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Eingang](node-cluster-input)** — einen Cluster-Eingangssockel deklarieren.

<img src="../images/icons/node-cluster-output.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Ausgang](node-cluster-output)** — einen Cluster-Ausgangssockel deklarieren.
