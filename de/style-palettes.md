<!-- breadcrumb -->
[Home](Home) › Stilpaletten & Neu einfärben

‹ Zurück: [Verschweißen & Nähte](weld-seams) | Weiter: [Maße](dimensions) ›

# Modellieren — Bearbeiten

<!-- /breadcrumb -->

# Stilpaletten & Neu einfärben

*Acht fertige Konturen pro Palette — Bleistiftgrade, technische Federspitzen, Zeichennormen — ausgewählt im Ebenen-Bedienfeld und in einem Schritt auf eine ganze Zeichnung angewendet.*

Jedes Objekt, das du zeichnest, trägt eine **Kontur**: eine Farbe, eine Breite und eine optionale Strichelung. Statt diese von Hand festzulegen, gibt dir Locus **Stilpaletten** — benannte Sätze von acht fertigen Konturen, mit denen du im Stilstreifen des **[Ebenen-Bedienfelds](layers-panel)** einfärbst. Wähle eine Palette, klicke eine Farbprobe an, und die ausgewählte Geometrie übernimmt diese Kontur.

## Konturbreite ist echte Millimeter

Die Breite einer Kontur wird in **Millimetern** gemessen, nicht in Bildschirmpixeln — dieselben Stärken, zu denen ein Zeichner greift (die ISO-128-Reihe läuft 0,13, 0,18, 0,25, 0,35, 0,50, 0,70, 1,00, 1,40 mm). Breiten skalieren mit dem Zoom, sodass eine 0,13-mm-Haarlinie und eine 1,4-mm-Starklinie ihr echtes Verhältnis beim Zoomen behalten, und sie exportieren in diesen echten Größen.

## Farbproben können durchscheinend sein

Die Farbe einer Farbprobe kann ihre eigene Deckkraft tragen — die acht Pigmente der Palette **Buntstift** sind alle mit teilweiser Deckkraft eingefärbt, weshalb sie durchscheinend statt flach wirken. Fülle oder umrande mit einer Farbprobe mit einer Deckkraft unter 100 %, und die Geometrie, auf die sie angewendet wird, rendert um diesen Betrag durchsichtig, genau wie das Alpha eines Farbe-Knotens.

## Die acht Paletten

<p align="center"><a href="../images/de/diagrams/style-palettes.png"><img src="../images/de/diagrams/style-palettes.png" width="100%" alt="Die acht Stilpaletten als Raster — jede Palette eine Reihe ihrer acht geordneten Konturplätze (Graphit 4H bis 6B, Rapidograph-ISO-Federn, Buntstift-Farbring, Sepia, ISO-128-strichcodiert, Blaupause, AutoCAD, Fusion), mit den Plätzen in Spalten über alle Paletten hinweg ausgerichtet"></a></p>

Jede Palette besteht aus acht Farbproben, die eine Idee teilen. Eine reine Kontur-Farbprobe färbt eine Form neu ein, ohne ihre Füllung zu berühren.

*Die acht Zeichentinten-Konturpaletten. Wende eine Farbprobe an, um eine Form neu einzufärben; **Neu einfärben** bildet jedes Objekt auf denselben Platz einer neuen Palette ab. Konturen werden in ihren echten Millimeterstärken gezeigt, sodass die Breitenverläufe und die strichcodierten ISO-/Blaupause-Plätze echt wirken.*

- **Graphit** — Bleistiftgrade 4H → 6B; die Kontur wird zusammen dunkler und dicker. *(Auf dunklem Grund wird diese Palette zu **Kreide** — derselbe Verlauf, blass gefahren.)*
- **Rapidograph** — eine schwarze Tinte, acht Federn über die ISO-128-Breitenreihe.
- **Buntstift** — acht durchscheinende Pigmente in einer Stärke, gleichmäßig um den Farbkreis verteilt (OKLCh, konstante Helligkeit und Sättigung) — zum Auseinanderhalten von Teilen, nicht für Hierarchie. Grau gehört zu Graphit.
- **Sepia** — Bister und Eisengalltinte, das Manuskript-Register, als Verdünnungen von einer dünnen Lasur bis zu voller Tintenstärke gefahren.
- **ISO 128** — der Zeichenstandard, bei dem das **Strichmuster die Bedeutung trägt**: sichtbar, verdeckt, Mittellinie, Phantom, Schnittebene, Bemaßung, Schraffur.
- **Blaupause** — Cyanotypie-Blau: auf Papier die Diazo-Umkehrung, auf dunklem Grund der Abzug selbst.
- **AutoCAD** — die Indexfarben (rot / gelb / grün / cyan / blau / magenta / …) auf Schwarz, mit farbkodierter Linienstärke — Modellraum, kein Plot.
- **Fusion** — Beschränkungsstatus als Farbe: Schwarz ist gelöst, Blau hat noch Freiheit, Orange ist Konstruktion.

## Hell und Dunkel sind getrennte Sätze

Die Paletten sind **zweimal** verfasst — einmal für einen hellen Grund, einmal für einen dunklen — weil eine Kontur nicht grundneutral ist: Graphits nahezu-schwarzes 6B verschwindet auf einer dunklen Leinwand, sodass seine dunkle Form (**Kreide**) den Verlauf andersherum in blassen Konturen fährt, um dasselbe zu bedeuten. Das Umschalten der App zwischen Hell und Dunkel hält dich auf derselben Palette — die Plätze stimmen zwischen den beiden Sätzen überein — und die Farbproben verfassen sich einfach für den neuen Grund neu.

## Einen Stil anwenden, und was neue Geometrie erbt

Klicke eine Farbprobe an, um die aktuelle Auswahl einzufärben. Ist **nichts** stilfähig ausgewählt, wird die Farbprobe, die du wählst, **klebrig** — neue Geometrie übernimmt sie. Aber wenn du *etwas* ausgewählt hast und dessen Objekte sich auf einen Stil einigen, erbt neue Geometrie stattdessen **diesen**, sodass, was du zeichnest, zu dem passt, was schon da ist. Das Aufheben der Auswahl kehrt zur klebrigen Farbprobe zurück.

## Stil kopieren — die Pipette

Um ein Objekt wie ein anderes aussehen zu lassen, benutze **Stil kopieren** (die Pipette — aus der Befehlspalette). Wähle zuerst das Objekt oder die Objekte aus, die du ändern willst, führe Stil kopieren aus, dann klicke das Objekt an, dessen Aussehen du willst: sein ganzer Stil — **Füllung, Konturfarbe, Breite und Strichelung** — wird in einem Schritt an deine Auswahl übergeben. Ein Feld, das die Quelle nicht trägt (sagen wir, sie hat keine Füllung), wird auf den Zielen *gelöscht*, statt zurückgelassen zu werden, sodass das Ergebnis wirklich der Quelle entspricht. Es landet als ein einzelner Rückgängig-Schritt, und **Esc** bricht die Auswahl ab.

## Neu einfärben — eine ganze Zeichnung umstylen

**Neu einfärben** überführt eine ganze Zeichnung in einem Zug in die ausgewählte Palette. Der aktuelle Stil jedes Objekts wird gegen die Farbproben jeder Palette abgeglichen und auf **denselben Platz** des Ziels neu eingefärbt — Graphits *HB* wird zu Sepias *mittel*, ISO 128's *verdeckt* wird zu Blaupause's *verdeckt*, und so weiter. Es ist ein einzelner Rückgängig-Schritt, und es reicht über einen Hell↔Dunkel-Wechsel hinweg: Es durchsucht beide verfassten Sätze, sodass ein im hellen Modus eingefärbtes Objekt auch nach dem Wechsel zu Dunkel korrekt neu einfärbt.

Strichelung wird auch abgeglichen: Ein gestricheltes Objekt fällt nie auf eine durchgezogene Farbprobe zurück (sonst würde ISO 128's *verdeckt* als *sichtbar dünn* gelesen, was sich nur durch die Strichelung unterscheidet), und das Einfärben in einen durchgezogenen Platz löscht eine Strichelung, die der vorherige Platz gesetzt hatte.

> [!TIP]
> Paletten ändern **wie** eine Zeichnung liest — ihre Tinte — nicht die Geometrie. Neu einfärben ist der schnellste Weg, eine Konstruktion als Bleistift, als Blaupause oder im ISO-Zeichenregister zu sehen, ohne irgendetwas neu zu zeichnen.

## Verwandte Themen

- [Das Ebenen-Bedienfeld](layers-panel) — wo der Stilstreifen lebt
- [Farbthemen](themes) — die eigenen UI-Farben der App, eine andere Sache als diese Zeichentinten
- [SVG exportieren](export-svg) · [DXF exportieren](export-dxf)
