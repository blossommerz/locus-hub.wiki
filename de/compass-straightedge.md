<!-- breadcrumb -->
[Home](Home) › Zirkel & Lineal

‹ Zurück: [Ellipsen](ellipses) | Weiter: [Rechtecke & Quadrate](rectangles) ›

# Modellieren — Zeichnen

<!-- /breadcrumb -->

# Zirkel-und-Lineal-Konstruktion

*Der Papier-Geometrie-Kniff: zeichne eine vollständige Linie oder einen vollständigen Kreis, markiere nur die Kreuzungen, die dich interessieren, und lass den Rest verschwinden.*

<p align="center"><a href="../images/de/diagrams/cs-construction.png"><img src="../images/de/diagrams/cs-construction.png" width="52%" alt="Eine fertige Konstruktion: die Trägerlinien und -kreise haben sich zurückgezogen, übrig bleiben nur die Markierungen und gezogenen Bögen — die Kreuzungen und Kurven, die behalten wurden — über der Basislinie."></a></p>

Klassische Zirkel-und-Lineal-Konstruktionen häufen sich schnell an — jeder Schritt hinterlässt eine ganze Linie oder einen ganzen Kreis auf der Seite, wenn du nur eine Kreuzung brauchtest. Locus' Zirkel-und-Lineal-Werkzeuge behalten die **Kreuzungen** und räumen die **Träger** weg.

Die Idee: zeichne eine Konstruktionslinie oder einen Konstruktionskreis, klicke die Schnittpunkte an, die es wert sind, behalten zu werden, um **Markierungen** darauf abzulegen, dann schließe ab — der vollständige Träger zieht sich in eine versteckte Hilfsgruppe zurück, übrig bleiben nur deine Markierungen.

## Die drei Werkzeuge

Alle drei leben im **[Zeichnen-Menü](menu-draw)** (und der Befehlspalette):

- **Lineal** — eine Konstruktions**linie** durch zwei Punkte.
- **Zirkel** — ein Konstruktions**kreis** aus einem Zentrum und einem Punkt darauf.
- **Zirkel: Radius** — ein Konstruktionskreis aus einem Zentrum und einer **Größenquelle** (ein bestehender Kreis, Bogen oder Segment legt den Radius fest). Wähle den fertigen Kreis aus, und die Statusleiste nennt seine Quelle, wobei dieses Objekt schwach hervorgehoben wird — siehe [Zirkel: Radius](draw-compass-radius).

## Der Ablauf

<p align="center"><a href="../images/de/diagrams/straightedge-steps.png"><img src="../images/de/diagrams/straightedge-steps.png" width="100%" alt="Der dreistufige Ablauf an einem Konstruktionskreis, der eine Linie kreuzt: 1) den Träger zeichnen (gestrichelter Konstruktionskreis); 2) die Kreuzungen markieren und die Bögen ziehen — die Schnittpunkte, Markierstriche und ein gezogener Bogen erscheinen alle auf dem lebenden Träger; 3) abschließen — der Träger zieht sich zurück, übrig bleiben nur die Markierungen und der gezogene Bogen."></a></p>

1. **Den Träger zeichnen.** Wähle ein Werkzeug und platziere seine Punkte — der Träger zeigt sich gestrichelt in der Vorschau, im selben Look wie eine Form mitten im Zeichnen.
2. **Die Kreuzungen markieren.** Klicke, wo der Träger andere Geometrie kreuzt. Jeder Klick legt eine kurze **Markierung** zentriert auf dieser Kreuzung ab.
3. **Abschließen** mit **Esc** oder **Enter.** Der Träger — seine Linie/sein Kreis, seine definierenden Punkte und jede Kreuzung, die du markiert hast — zieht sich in eine feststehende versteckte Hilfsgruppe zurück („Versteckte Linien“ / „Versteckte Kreise“). Nur die Markierungen bleiben sichtbar. Punkte, die schon vor Beginn in deiner Zeichnung waren, bleiben, wo sie sind — nur das von der Konstruktion selbst geschaffene Gerüst wird weggesteckt.

## Bögen und Segmente ziehen

<p align="center">
<a href="../images/de/diagrams/cs-construct-compass.png"><img src="../images/de/diagrams/cs-construct-compass.png" width="41%" alt="Markieren und Ziehen auf einem lebenden Zirkelkreis (gepunkteter Träger): schwarze Markierstriche sitzen an den Kreuzungspunkten — einer an einem Schnittpunkt (hohler schwarzer Ring), einer an einem eingerasteten Punkt (grüner Einrast-Ring) — und ein schwarzer gezogener Bogen läuft entlang des unteren Kreises. Konstruktionspunkte werden gezeigt; der gezogene Bogen des anderen Kreises sitzt im Hintergrund."></a>
&nbsp;&nbsp;&nbsp;
<a href="../images/de/diagrams/cs-construct-straightedge.png"><img src="../images/de/diagrams/cs-construct-straightedge.png" width="24%" alt="Markieren und Ziehen auf einer lebenden Lineal-Linie (gepunktet, unendlich): mit den Zirkelmarkierungen schon vorhanden, liegt ein schwarzes gezogenes Segment entlang der Linie, und schwarze Markierstriche kreuzen sie, einer am Schnittpunkt mit einem Zirkelbogen. Konstruktionspunkte werden gezeigt."></a>
</p>

Markieren kennzeichnet eine Kreuzung; **Ziehen** legt den tatsächlichen Bogen oder das Segment fest, das du konstruierst. Im Markiermodus legt ein **Klick** eine Markierung ab — aber ein **Ziehen** zieht ein echtes Objekt, festgelegt auf den Träger: einen **gezogenen Bogen** entlang eines Zirkelkreises, ein **gezogenes Segment** entlang einer Lineal-Linie. Es ist die produktive Hälfte des klassischen Zirkel-und-Lineal-Kniffs.

Auf Papier hältst du, sobald die Zirkelspitze steht, nicht an, um Werkzeuge zu wechseln — du legst die Markierungen ab, die du willst, und ziehst die vollständigen Bögen, die du willst, in derselben Passage, alles bei dieser einen Zirkeleinstellung. Locus vereint sie genau deshalb: Markieren und Ziehen sind keine getrennten Modi oder getrennten Schritte, nur ein **Klick** gegenüber einem **Ziehen** auf demselben lebenden Träger.

1. **Ziehe entlang des Trägers** statt zu klicken. Die Vorschau reitet auf dem Träger — ein Bogen, der sich entlang des Zirkelkreises biegt, ein Segment, das auf der Lineal-Linie liegt — mit einem Punkt an jedem Ende, der markiert, wo er verankert wird.
2. **Enden rasten an dem ein, was schon da ist.** Jedes Ende bevorzugt, in dieser Reihenfolge: einen bereits auf dem Träger sitzenden Punkt, dann eine Kreuzung des Trägers mit anderer Geometrie, dann einen frischen Punkt, der daran entlanggleitet — und beide Enden erhalten dieselbe Behandlung. Das **erste** Ende (wo du drückst) rastet genau wie das zweite (wo du loslässt), sodass ein Zug, der direkt auf einem bestehenden Punkt oder einer Kreuzung beginnt, das schon ab dem ersten Pixel zeigt, nicht erst wenn er fertig ist.
3. **Der Zirkel behält seinen Radius.** Ein gezogener Bogen übernimmt das eigene Zentrum des Träger-Kreises, sodass sein Radius *der* Zirkelradius ist — nichts einzustellen, nichts synchron zu halten. Er wickelt sich, wie du ziehst, nicht immer den kurzen Weg herum.

Ein Ende, das du durch Ziehen **erschaffst**, ist ein Gleiter auf dem Träger — ein echter, bearbeitbarer Punkt, kein Wegwerf-Gerüst. Er versteckt sich beim Ziehen an Ort und Stelle und wird mit dem Rest der Konstruktion weggeräumt, aber du kannst ihn aus dem Ebenen-Bedienfeld wieder einblenden und entlang seines Trägers ziehen, um den Zug später neu zu platzieren. Ein Ende, das du **wiederverwendest** — ein bestehender Punkt oder eine Kreuzung — bleibt sichtbar. Ein gezogenes Objekt ist gewöhnliche Geometrie: es wird gestylt, geschichtet (liest als **gezogener Bogen** / **gezogener Strich**) und exportiert wie jeder andere Bogen oder jedes andere Segment, es kann selbst markiert werden, und es auszuwählen lässt sein ganzes Trägersystem aufleuchten, genauso wie eine Markierung es tut.

Ein Klick und ein Ziehen werden beim Loslassen unterschieden, sodass ein kleines Wackeln immer noch als Klick zählt — und ein einfacher Klick markiert weiterhin einfach nur.

## Markierungen sind echte Geometrie

Eine Markierung ist keine besondere Anmerkung — es ist ein gewöhnliches kurzes **Segment** (Lineal) oder ein **Bogen** (Zirkel), dessen Endpunkte auf dem Träger reiten. Also **stylt, schichtet, exportiert und löscht** eine Markierung sich wie jedes andere Segment oder jeder andere Bogen, und sie bleibt live auf ihrem Träger: bewege, woraus der Träger gebaut wurde, und die Markierung folgt.

Im Ebenen-Bedienfeld liest sich eine Markierung als **Markierstrich (Segment)** oder **Markierbogen (Bogen)**, damit du sie von gewöhnlicher Geometrie unterscheiden kannst.

## Eine Konstruktion auswählen

<p align="center">
<a href="../images/de/diagrams/cs-select-compass.png"><img src="../images/de/diagrams/cs-select-compass.png" width="41%" alt="Eine ausgewählte Zirkelkonstruktion: der zurückgezogene Träger-Kreis wird blau enthüllt, seine Markierungen schwarz, und der ausgewählte gezogene Bogen rot."></a>
&nbsp;&nbsp;&nbsp;
<a href="../images/de/diagrams/cs-select-ruler.png"><img src="../images/de/diagrams/cs-select-ruler.png" width="24%" alt="Eine ausgewählte Lineal-Konstruktion: die Träger-Linie wird blau enthüllt und läuft von Rand zu Rand, mit dem ausgewählten gezogenen Segment in Rot und einer Markierung in Schwarz."></a>
</p>

Klicke ein beliebiges Teil einer Konstruktion an — eine Markierung, einen gezogenen Bogen, sogar den zurückgezogenen Träger —, und Locus lässt das gesamte System aufleuchten, zu dem es gehört. Der Träger-Kreis (oder die Linie) wird enthüllt und in **Blau** gezeichnet, zusammen mit den darauf gebauten Markierungen und Zügen, während genau das Stück, das du angeklickt hast, oben in **Rot** gezeichnet wird. Es beantwortet zwei Fragen auf einen Blick: was sich alles zusammen als eine Konstruktion bewegt, und welche Markierung du gerade in der Hand hast.

## Zu einem Zirkel- oder Lineal-System hinzufügen

Während eine Konstruktion ausgewählt ist, rufe ihr Werkzeug erneut auf — **Zirkel** für ein Kreissystem, **Lineal** für ein Liniensystem —, und Locus öffnet dieses System wieder, statt ein neues zu beginnen: der zurückgezogene Träger erscheint wieder, und du fällst zurück in den Markier-und-Zieh-Modus, frei, mehr Markierungen und gezogene Bögen hinzuzufügen. Schließe erneut ab, um es wegzustecken.

## Auf einen versteckten Träger einrasten

Auch nachdem der Träger versteckt ist, bleibt er ein **live Einrastziel** — du kannst weiterhin neue Punkte darauf und auf seine Kreuzungen einrasten. Das ist es, was dich weiter auf einer weggesteckten Konstruktion aufbauen lässt. (Gewöhnliche versteckte Objekte rasten nicht ein; nur diese Konstruktionsträger tun es, genauso wie Hilfslinien einrastbar bleiben.)

## Markierungen nachträglich anpassen

- **Größe ändern:** wähle eine oder mehrere Markierungen aus und drücke **Auf / Ab**, um sie größer oder kleiner zu machen. **Umschalt** bewegt zehnmal so weit, **Option** ein Zehntel. Es ist ein Rückgängig-Schritt.
- **Weitere Markierungen hinzufügen:** mit einem beliebigen Teil eines Markiersystems ausgewählt, rufe das passende Werkzeug erneut auf (Lineal für ein Liniensystem, Zirkel für einen Kreis) — Locus enthüllt den zurückgezogenen Träger und lässt dich zurück in den Markiermodus fallen, statt neu zu beginnen.
- **Eine Markierung auszuwählen isoliert ihr System:** klicke eine Markierung an, und alles Zugehörige — ihr Anker, ihre Geschwister-Markierungen, der Träger und die Punkte des Trägers — verblasst zurück, sodass du nur diese Konstruktion siehst, mit der ausgewählten Markierung oben deckend gezeichnet.

Die Standard-Markierungslänge wird in den [Einstellungen](preferences) gesetzt — getrennte Längen für Zirkel- und Lineal-Markierungen.

> [!CAUTION]
> **Gegen den Build prüfen**
> Dies ist eine junge Funktion. Die Werkzeugnamen, das Menü, unter dem sie sitzen, und die Markierungs-Anpassungstasten sind zum Zeitpunkt des Schreibens aktuell — prüfe gegen deine Version, falls etwas nicht passt.

## Verwandt

- [Kreise & Bögen](circles-arcs) · [Linien, Strahlen & Segmente](lines)
- [Einstellungen](preferences) — Markierungslänge
