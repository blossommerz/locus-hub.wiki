<!-- breadcrumb -->
[Home](Home) › Einstellungen

‹ Zurück: [Versionierung](versioning) | Weiter: [Farbthemen](themes) ›

# Einstellungen & Sprache

<!-- /breadcrumb -->

# Einstellungen

*Lege deine Arbeitseinheit fest, stelle ein, wie die Befehlspalette sortiert, und behalte deine Ansichtseinstellungen zwischen Sitzungen.*

Locus führt einen kleinen Satz von Einstellungen, die prägen, wie die App aussieht und sich verhält, während du arbeitest. Du erreichst sie über **Einstellungen…** im App-Menü, oder mit **⌘,** (**Strg+,** unter Windows).

> [!TIP]
> Einstellungen ist für *Verhalten* — Einheiten, Bewegungsschritt, die Befehlspalette. Um die **Farben** der App zu ändern, benutze den separaten Dialog **Farbthemen…** (direkt unter Einstellungen… im App-Menü). Siehe [Farbthemen](themes).

> [!CAUTION]
> **Gegen den Build prüfen**
> Das Einstellungssystem befindet sich noch im Aufbau. Erwarte, dass die Liste der Einstellungen wächst, und prüfe die genauen Optionen gegen die Version, die du ausführst.

## Arbeitseinheit

Geometrie wird in Locus immer in Millimetern gespeichert, aber du wählst die Einheiten, die du *siehst und eintippst*. Wähle aus:

- Millimeter
- Zoll
- Fuß
- Meter

Das Ändern der Arbeitseinheit **beschriftet** nur die Zahlen in den X/Y-Feldern des Ebenen-Bedienfelds neu — es skaliert nie deine Geometrie um. Ein Kreis, der 25,4 mm misst, liest sich einfach als 1,0 Zoll, wenn du zu Zoll wechselst. Die Änderung gilt live: Das Bedienfeld beschriftet sich an Ort und Stelle neu, ohne Neuladen.

Dieselbe Einheit steuert auch den Pfeiltasten-Bewegungsschritt (siehe unten), sodass ein Standardschritt von 0,1 sich als 0,1 mm in Millimetern liest und beim Wechsel der Einheit natürlich skaliert.

### Der Knotengraph ist immer in Millimetern

Die Arbeitseinheit beschriftet nur die **Modellier**-Seite neu. Der Knotengraph folgt ihr nicht — **Zahlen-Eingänge von Knoten sind immer in Millimetern**, egal welche Arbeitseinheit du hast. Nichts auf der Knotenseite ist einheitensensibel, denn nicht alle Zahlen eines Knotens sind Längen: Anzahl X und Abstand X sitzen nebeneinander, und Saat, Index und Winkel sind gar keine Längen. Es gibt keine sinnvolle einzelne Einheit, um sie neu zu beschriften, also bleiben sie in mm.

Das ist in Ordnung, solange du in mm arbeitest. Aber sobald deine Arbeitseinheit *nicht* mm ist, zeigen die beiden Bereiche Zahlen, die gleich aussehen, aber Verschiedenes bedeuten — eine `25` im Ebenen-Bedienfeld sind 25 Zoll, während eine `25` auf einem Knoten 25 Millimeter sind. Also sagt Locus es deutlich: Ein Warnstreifen erscheint oben im Knotenbereich, direkt unter seiner Symbolleiste, mit dem Text

> ⚠ Knotenwerte sind in Millimetern — Arbeitseinheit ist Zoll

gezeichnet in der Auswahl-Hervorhebung deines Themas, sodass er kaum zu übersehen ist. Er erscheint nur, solange die Arbeitseinheit nicht mm ist — wechsle zurück zu Millimetern, und er verschwindet von selbst. Du kannst ihn auch mit dem **×** auf dem Streifen wegklicken; er bleibt für den Rest dieses App-Laufs weggeklickt (das Schließen und erneute Öffnen des Knotenfensters bringt ihn nicht zurück) und wird bei einem echten Neustart oder wenn du das nächste Mal mm verlässt, wieder scharf gemacht.

## Bewegungsschritt

Wenn der Modellierbereich fokussiert ist und du nicht in ein Feld tippst, bewegen die Pfeiltasten ausgewählte freie Punkte um einen kleinen Schritt. Halte **Shift**, um den zehnfachen Weg zurückzulegen. Du legst den Grundschritt in den Einstellungen fest, ausgedrückt in deiner aktuellen Arbeitseinheit (Standard 0,1).

## Autospeicher-Intervall

Wie oft Locus im Hintergrund einen **Wiederherstellungs-Schnappschuss** deiner Arbeit schreibt, in Sekunden — **Standard 120**. Der Schnappschuss ist ein Sicherheitsnetz abseits des Hauptwegs; er berührt nie deine gespeicherte `.locus`-Datei, und wenn die App unerwartet beendet wird, bietet der nächste Start an, die wiederhergestellte Arbeit zurückzuholen. Siehe [Speichern & Öffnen](save-open) für das ganze Bild.

Autospeichern ist eine **lizenzierte Funktion** — das Intervall gilt, wenn deine Kopie von Locus lizenziert ist.

## Markierungslänge

Zwei Einstellungen, in Millimetern, legen die Standardlänge der Markierungen fest, die die Werkzeuge [Zirkel & Lineal](compass-straightedge) hinterlassen — eine für **Zirkel**-Markierungen (Bogen) und eine für **Lineal**-Markierungen (Linie). Das ist nur die Startlänge; du kannst jede Markierung danach mit den Pfeiltasten Auf/Ab in der Größe ändern.

## Befehls-Sortiergrenze

Die Befehlspalette lernt, welche Befehle du am meisten nutzt, und lässt sie nach oben schweben. Unkontrolliert könnte ein Befehl, den du einmal Dutzende Male ausgeführt hast, für immer oben angepinnt bleiben — selbst nachdem du den Arbeitsmodus wechselst.

Die **Befehls-Sortiergrenze** begrenzt, wie stark der Verlauf eines einzelnen Befehls in diese Sortierung einfließen kann. Sobald ein Befehl die Grenze erreicht, schieben weitere Verwendungen ihn nicht mehr höher, sodass die Reihenfolge auf das reagiert, was du gerade tust.

- Standardgrenze: 10
- Minimum: 1
- Speichert live, während du sie änderst

Wenn du einen Befehl mit einer sehr hohen historischen Zahl von vorher hattest, gilt die Grenze auch beim Lesen — sodass er nach einem Moduswechsel nicht oben festhängen bleibt.

## Punkte automatisch ausblenden

Standardmäßig aus. Wenn aktiviert, werden die Punkte, die eine Operation *als Nebenprodukt erzeugt* — die zusätzlichen Punkte, die sich beim Zeichnen von Kurven ansammeln — in dem Moment ausgeblendet, in dem die Operation abgeschlossen ist, um eine geschäftige Konstruktion lesbar zu halten. Sie werden nicht verschoben oder gruppiert: Sie bleiben genau dort, wo sie sind, lösen und rasten weiterhin ein, behalten ihre Zeile im Ebenen-Bedienfeld und kommen mit ihrem eigenen Auge-Schalter zurück.

Drei Regeln verhindern, dass etwas ausgeblendet wird, das du behalten wolltest:

- Punkte, die bereits vor der Operation da waren, werden nie berührt.
- Ein erzeugter Punkt, von dem etwas *außerhalb* der Operation abhängt, bleibt sichtbar — er ist jetzt Teil der Zeichnung, nicht Gerüst.
- Eine Operation, deren gesamter Zweck Punkte sind — Punkt, Mittelpunkt, Schnittpunkt — lässt sie in Ruhe.

## Raster- und Achsenanzeige

Locus merkt sich deine Ansichtseinstellungen — etwa ob Raster und Achsen angezeigt werden, ob Raster, Achsen und Punktbeschriftungen angezeigt werden — sodass dein Arbeitsbereich zwischen Sitzungen so zurückkommt, wie du ihn verlassen hast.

> [!TIP]
> Die meisten Einstellungen gelten in dem Moment, in dem du sie änderst. Die einzige Ausnahme ist die Sprache, die das Fenster neu lädt, damit sich jedes Menü und jede Beschriftung neu aufbaut — siehe [Sprache & Internationalisierung](internationalization).
