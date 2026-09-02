<!-- breadcrumb -->
[Home](Home) › Schieberegler & Zahlen-Eingänge

‹ Zurück: [Knoten hinzufügen & verbinden](adding-nodes) | Weiter: [Den Knotengraphen aufgeräumt halten](organizing) ›

# Das Knotenfenster

<!-- /breadcrumb -->

# Schieberegler & Zahlen-Eingänge

*Speise Zahlen in den Knotengraphen ein — mit Schiebereglern, Konstanten und Bereichs-Kurzschreibweise.*

Die meisten Muster werden von Zahlen gesteuert — Anzahlen, Winkel, Versätze. Locus gibt dir zwei Wege, sie zu liefern, plus Abkürzungen, um den Bereich eines Schiebereglers schnell festzulegen.

## Der Schieberegler-Knoten

Ein **Schieberegler** ist ein ziehbarer Wert mit einem konfigurierbaren Bereich. Ziehe seinen Griff, um eine Zahl zu durchlaufen, und alles nachgelagert aktualisiert sich live — perfekt, um eine Anzahl oder einen Versatz nach Augenmaß einzustellen. Sein einzelner Ausgang kann so viele Eingänge speisen, wie du willst, sodass ein Schieberegler mehrere Knoten gleichzeitig steuern kann.

Doppelklicke den Wert des Schiebereglers, um ein kleines Panel zu öffnen, in dem du den genauen **Wert** festlegst (das Feld ist zuerst fokussiert — tippe eine Zahl und drücke Return), zusammen mit seinem Min, Max und Schritt.

## Der Zahl-Knoten

Eine **Zahl** ist die einfachste Quelle: eine feste numerische Konstante mit einem Ausgang und keinem Bereich oder Schritt. Doppelklicke ihr Feld und tippe den Wert. Benutze sie, wenn du eine feste Zahl willst, die sich nicht bewegt, statt etwas zum Ziehen.

> [!NOTE]
> Viele Knoten-Eingänge akzeptieren eine Zahl, die direkt in den Sockel getippt wird, kein separater Knoten nötig. Greife zu einem Schieberegler- oder Zahl-Knoten, wenn du einen Wert im ganzen Knotengraphen *wiederverwenden* oder live ziehen willst.

## Eine Quelle benennt sich selbst

Verdrahte einen Schieberegler-, Zahl- oder Farbe-Knoten in einen Eingang, und er benennt sich selbst nach dem um, was er steuert — ein blanker „Schieberegler", der Rasters **Anzahl X** speist, benennt sich zu **Raster Anzahl X** um, sodass ein Knotengraph voller Quellen liest, was sie *tun*, statt einer Reihe identischer „Schieberegler"-Kästen. Steuere mehrere Eingänge eines Knotens, und er übernimmt ihren gemeinsamen Namen: Anzahl X und Anzahl Y zusammen lesen sich als **Raster Anzahl**. Benenne ihn selbst um, und Locus lässt deinen Namen in Ruhe; das Trennen benennt ihn nie um. (Quellen, deren Ausgang Geometrie ist, werden gelassen, wie sie sind.)

## Bereichs-Kurzschreibweise: Min, Standard, Max

Statt einen Schieberegler zu platzieren und seine Konfiguration zu öffnen, tippe drei durch Komma getrennte Zahlen in die Knotensuche — zum Beispiel `0,0.05,1`. Locus liest sie als **Min, Standard, Max** und erstellt einen Schieberegler, der bereits auf diesen Bereich eingestellt ist. Es ist der schnellste Weg, einen einsatzbereiten Schieberegler hochzuziehen.

Die Anzahl der Dezimalstellen, die du im **Standard** eintippst, legt den Schritt fest:

- `0.05` hat zwei Dezimalstellen, also ist der Schritt `0.01`
- `5` hat keine, also ist der Schritt `1`
- `0.050` hat drei, also ist der Schritt `0.001`

Wenn du den Bereich rückwärts eingibst (Min größer als Max), tauscht Locus sie, und es klemmt den Standard in den Bereich.

## Auf Schritt einrasten

Ein Schieberegler landet immer nur auf Werten seiner eigenen Reihe — beginnend beim Minimum und in Schritten der Schrittgröße nach oben (Min, Min + Schritt, Min + 2·Schritt, und so weiter). Ob du ziehst, einen Wert eintippst oder ihn im Konfigurationsdialog festlegst, das Ergebnis rastet auf ein echtes Reihenmitglied ein.

Zwei Dinge folgen daraus:

- Ein Schieberegler mit **Min 1, Schritt 2** erzeugt 1, 3, 5, 7, 9 — gemessen von *seinem* Minimum, nicht von null.
- Wenn das Maximum selbst nicht in der Reihe liegt, stoppt der Schieberegler beim größten Schritt darunter. Mit Min 1, Schritt 2, Max 10 endet er bei **9**, nicht bei 10.

> [!TIP]
> Weil ein mit N Dezimalstellen eingetippter Standard immer mit einem Schritt dieser Größe übereinstimmt, erzeugt die `Min,Standard,Max`-Kurzschreibweise immer einen Standardwert, der bereits in der Reihe liegt.
