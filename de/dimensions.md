<!-- breadcrumb -->
[Home](Home) › Maße

‹ Zurück: [Stilpaletten & Neu einfärben](style-palettes) | Weiter: [Lineale](rulers) ›

# Anmerkungen

<!-- /breadcrumb -->

# Maße

*Platziere Maß-Anmerkungen auf deiner Zeichnung, wähle, was jede misst, stile um, wie sie aussehen — und exportiere sie originalgetreu.*

Ein Maß ist eine Messung, die du direkt auf die Zeichnung platzierst, um die Größe von etwas anzugeben — die Art von Maßlinie, mit Hilfslinien und Pfeilspitzen, die du auf einer technischen Zeichnung erwarten würdest. Es liest seine Messung live ab und beschriftet sie mit der Zahl.

Anders als eine Konstruktion ist ein Maß rein eine Anmerkung: es wird nie Teil deiner Geometrie, und nichts, was du baust, hängt davon ab — es ist da, um eine Messung zu kommunizieren, nicht um eine anzutreiben. Es **exportiert** aber. Maße kommen als saubere, portable Geometrie auf ihrer eigenen **Annotations**-Ebene heraus, sodass sie in Illustrator, DXF/CAD und der Laser-Pipeline gleich gerendert werden — und trennbar vom Schnittpfad bleiben. Siehe [SVG exportieren](export-svg) und [DXF exportieren](export-dxf).

Du kannst ein Maß auch **im Knotengraphen** bauen — siehe [Maß: Linear](node-dimension-linear), [Maß: Winkel](node-dimension-angle) und [Maß: Radial](node-dimension-radial). Ein knotengebautes Maß verhält sich und exportiert genau wie ein handgezeichnetes.

## Drei Maß-Werkzeuge

Maße sind auf drei dedizierte Werkzeuge aufgeteilt, jedes im Menü **Zeichnen**:

- **[Maß: Linear](draw-dimension)** — der gerade-Linien-Abstand zwischen zwei Punkten (ausgerichtet, horizontal oder vertikal).
- **[Maß: Winkel](draw-dimension-angle)** — der Winkel zwischen zwei Kanten oder über drei Punkte.
- **[Maß: Radial](draw-dimension-radial)** — der Radius (oder Durchmesser) eines Kreises oder Bogens.

### Ein lineares Maß platzieren

Mit **Maß: Linear** arbeitest du in drei Klicks:

1. Klicke den Anfang der Spanne an. Ist dort ein Punkt, rastet das Ende darauf ein; sonst wird es an dieser Stelle abgelegt. Du kannst statt zwei freier Punkte auch ein **Segment oder eine Kante** anklicken — fahre über ein Segment, und es hebt sich hervor, bereit, seine Länge zu messen.
2. Klicke das Ende der Spanne auf dieselbe Weise an.
3. Klicke, wo die Maßlinie sitzen soll — das legt fest, wie weit sie zur Seite dessen schwebt, was sie misst.

Eine live Vorschau folgt deinem Cursor, während du fortschreitest. Das fertige Maß zeigt Hilfslinien, die Maßlinie mit Pfeilspitzen und den Wert auf einem kleinen Chip, aufrecht entlang der Linie. Die Zahl liest sich in deiner aktuellen Arbeitseinheit (**Millimeter**), gerundet auf **bis zu vier Nachkommastellen mit gekürzten Nullen** — sodass ein glattes 25 mm als `25` erscheint, nicht als `25.0000`, während ein Wert, der die Genauigkeit braucht, sie zeigt. Dieselbe Regel gilt für den Radius/Durchmesser eines radialen Maßes und die Grad-Anzeige eines Winkel-Maßes.

**Radial** und **Winkel** haben jeweils ihre eigene Klickfolge — siehe ihre Seiten.

## Was jedes Maß misst

Ein Maß trägt einen **Typ**. Welche Typen verfügbar sind, hängt vom Werkzeug ab:

**Linear** (von Maß: Linear) — drei Typen, nachträglich umschaltbar:

- **Ausgerichtet** (Standard) — der gerade Abstand zwischen den zwei Punkten, entlang der Linie, die sie verbindet.
- **Horizontal** — nur die X-Spanne zwischen den zwei Punkten, jeden vertikalen Versatz ignorierend.
- **Vertikal** — nur die Y-Spanne zwischen den zwei Punkten, jeden horizontalen Versatz ignorierend.

Weil Horizontal und Vertikal eine einzelne Achse ablesen, kann dasselbe Punktpaar drei verschiedene Zahlen ergeben — den ausgerichteten Abstand, die Breite oder die Höhe.

**Radial** (von Maß: Radial) — **Radius** oder **Durchmesser** eines Kreises oder Bogens.

**Winkel** (von Maß: Winkel) — der **kleinere** Winkel (≤ 180°) zwischen zwei Kanten oder sein **reflexes** Ergänzungswinkel (> 180°).

## Den Typ eines Maßes wechseln

**Rechtsklicke ein bestehendes Maß**, um innerhalb seiner Familie zu wechseln — die Messung liest sich sofort aus denselben Auswahlen neu:

- ein **lineares** Maß → ausgerichtet ↔ horizontal ↔ vertikal;
- ein **radiales** Maß → Radius ↔ Durchmesser;
- ein **Winkel**-Maß → kleiner ↔ reflexer Winkel.

Der Wert-Chip und seine Beschriftung folgen dem neuen Typ. (Ein Wechsel *über* Familien hinweg — sagen wir ein lineares in ein radiales — gibt es nicht; wähle das Werkzeug, das zu dem passt, was du misst.)

## Radiale Platzierung: innen oder außen

Ein Radius-Maß hat zwei Standardplatzierungen, und Locus wählt zwischen ihnen danach, **wo du die Beschriftung platzierst**:

- Platziere die Beschriftung **innen** im Bogen, und die Maßlinie läuft vom Zentrum nach außen zum Bogen, mit der Pfeilspitze am Bogen nach außen zeigend und dem Text innen sitzend.
- Platziere sie **außen**, und eine Hinweislinie läuft von außen nach innen zum Bogen, die Pfeilspitze zeigt nach innen, und der Text sitzt außen.

Ziehe die Beschriftung über diese Grenze, um zwischen den beiden zu wechseln. Eine kleine **Zentrumsmarkierung** und eine gestrichelte radiale Hilfslinie zeigen die Geometrie, aus der der Radius abgelesen wird.

## Live und assoziativ

Wenn ein Maß-Ende an einen Punkt verankert ist, verfolgt es diesen Punkt. Bewege oder skaliere die Konstruktion, und der Wert des Maßes aktualisiert sich passend — es bleibt ehrlich, während sich der Entwurf ändert, statt bei dem Wert einzufrieren, den es beim Zeichnen hatte.

## Bearbeiten

Wähle ein Maß aus, und Griffe erscheinen. Ziehe die Maßlinie (oder ihre Enden), um zu ändern, wie weit sie zur Seite der gemessenen Spanne schwebt; ziehe die Beschriftung, um sie neu zu positionieren (und, bei einem radialen, um innen/außen zu wechseln). Ziehe einen Endpunkt-Griff auf einen anderen Punkt, um neu zuzuweisen, was dieses Ende misst — lass über einem Punkt los, um darauf zu verankern. Die **definierenden Punkte** eines Maßes zeigen sich auch im Ebenen-Bedienfeld als neu zuweisbare Zeilen, und der Zielkreis eines radialen bzw. die zwei Kanten eines Winkel-Maßes können dort ebenfalls neu zugewiesen werden.

> [!NOTE]
> Maße zeigen sich nur, wenn Ansicht ▸ Maße anzeigen aktiviert ist. Diese Einstellung wird zwischen Sitzungen gemerkt, zusammen mit den Raster- und Achsen-Schaltern.

## Ein Maß stylen

Wähle ein Maß aus, und der Stilstreifen lässt dich es wie jedes andere Objekt umgestalten:

- **Farbe** der Linie, Pfeilspitzen und Zahl.
- **Linienstärke** — wie dick die Maßlinie gezeichnet wird.
- **Strich** — eine gestrichelte Maßlinie, wenn du willst. Nur die Messlinie wird gestrichelt; die Hilfslinien, Pfeilspitzen und die Zahl bleiben durchgezogen. (Striche werden bei SVG beachtet; DXF fasst sie zu durchgezogen zusammen, passend dazu, wie LightBurn und Illustrator ein DXF lesen.)
- **Köpfe** — die Pfeilspitzen selbst: wähle den **Stil** (gefülltes Dreieck, offener Pfeil oder architektonischer Strich), schalte einen Kopf **pro Ende ein oder aus**, und setze seine **Länge × Breite in Millimetern**. Was du einstellst, wird exportiert.

Farbe, Stärke, Strich und Köpfe reisen alle mit Rückgängig mit und werden mit deiner Datei gespeichert.

## Originalgetreuer Export

Maße exportieren als echte, gebackene Geometrie — Hilfslinien, die Maßlinie, der Werttext und die Pfeilspitzen, alle zusammen unter einer **Annotations**-Gruppe (ein SVG-`<g>` / eine DXF-Ebene). Pfeilspitzen werden als tatsächliche gefüllte Formen gebacken, statt als SVG-Marker, sodass sie den Rundtrip in Illustrator, DXF/CAD und Laser-Importer unverändert überstehen. Da sie auf ihrer eigenen Ebene leben, kann der Laser sie beim Schneiden einfach ignorieren.

> [!NOTE]
> Die **Textgröße** des Werts wird noch in fester Größe gezeichnet und ist noch nicht anpassbar. Die Pfeilspitzen hingegen **sind** anpassbar — siehe die Zeile **Köpfe** oben.
