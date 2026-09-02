<!-- breadcrumb -->
[Home](Home) › SVG exportieren

‹ Zurück: [Speichern & Öffnen](save-open) | Weiter: [DXF exportieren](export-dxf) ›

# Speichern, Exportieren & Dateien

<!-- /breadcrumb -->

# SVG exportieren

*Exakte Vektorpfade aus einer Auswahl exportieren.*

Locus exportiert deine Geometrie als sauberes, exaktes SVG — die Art sauberer Vektordatei, die andere Werkzeuge wollen. Kurven bleiben Kurven; nichts wird hinter deinem Rücken in kleine gerade Segmente zerhackt.

## So exportierst du

Wähle die gewünschten Objekte aus, dann wähle **Datei ▸ Exportieren ▸ SVG** (in der Export-Gruppe des Datei-Menüs). Du wirst nach einem Dateinamen gefragt, und die Datei wird direkt auf die Festplatte geschrieben — in der Desktop-App über ein natives Speichern-Panel (Finder unter macOS, Explorer unter Windows), im Browser als direkter Download.

Es wird nur exportiert, was du **ausgewählt** hast. Gruppen entfalten sich automatisch zu ihren Mitgliedern, sodass die Auswahl einer Gruppe alles darin exportiert.

## Exakte Pfade, keine Facetten

Jede Form wird in ihrer wahren Vektorform geschrieben:

- **Segmente** exportieren als Linien.
- **Kreise** exportieren als echte Kreise.
- **Bögen** exportieren als echte Bögen.
- **Regionen und Boolesche Operationen** exportieren als exakte Umrisspfade (der Umriss eines Vollkreises fällt zurück zu einem einfachen Kreis).

Das Ergebnis wird in **Millimetern** gemessen, sodass es in jeden Arbeitsablauf in echter Größe passt. Weil die Pfade exakt statt facettiert sind, kommen Kanten glatt heraus — das ist es, was die Ausgabequalität hoch hält.

> [!NOTE]
> Ein paar Objekttypen können nicht exportiert werden und werden einfach übersprungen: **Punkte**, **unendliche Linien** und **Strahlen**. Eine Anzahl der übersprungenen Objekte kommt mit dem Export zurück, sodass du weißt, ob etwas ausgelassen wurde. Elliptische Bögen sind die eine Ausnahme von „exakt" — sie kommen als feine Vielpunkt-Kurve herüber.

## Füllungen exportieren mit

Geschlossene Formen tragen ihre **Füllung** in das SVG. Ein gefüllter Kreis, eine gefüllte Ellipse oder Region exportiert mit ihrer Füllfarbe, und ihre Deckkraft kommt als `fill-opacity`-Attribut mit (nur geschrieben, wenn sie unter voll liegt). Offene Formen haben nichts zu füllen und exportieren nur als Konturen.

> [!NOTE]
> Jede Regionskontur exportiert als eigener Pfad, sodass ein **Booleschen-Differenz-Loch** solide gefüllt würde, statt hindurchzustoßen. Für einen einzelnen gefüllten Kreis oder eine einfache Region — der übliche Fall — kommt die Füllung genau so heraus, wie du sie siehst.

## Gruppen und Ebenen in der Datei

Deine Struktur trägt sich in den Export: eine Gruppe wird zu einem verschachtelten `<g>` im SVG, eingebettet in ihre Ebene, sodass die Datei mit derselben Hierarchie öffnet, die du gebaut hast, statt als flacher Haufen Pfade. Und es sind nicht nur geschlossene Formen — **Punkte** kommen als kleine Kreismarken herüber, und **Maße exportieren ebenfalls** (siehe unten).

## Maße exportieren als Anmerkungen

Maße werden als echte, gebackene Geometrie exportiert — Hilfslinien, die Maßlinie, der Werttext und die Pfeilspitzen, alle zusammen, verschachtelt unter einer einzigen obersten **`Annotations`**-Gruppe. Zwei Dinge machen sie portabel:

- **Pfeilspitzen werden als echte gefüllte Formen gebacken**, nicht als SVG-`<marker>`-Elemente. Marker sind eine reine Web-Bequemlichkeit, die verlustbehaftet in Illustrator importiert und DXF- oder Laser-Importer nicht übersteht; eine gebackene gefüllte Dreiecksform (oder offener Pfeil / Strich) übersteht den Rundgang unverändert. Der Spitzenstil, das Ein/Aus pro Ende und die Größe stammen aus der **Spitzen**-Einstellung des Maßes — siehe [Maße](dimensions).
- **Sie sitzen auf ihrer eigenen `Annotations`-Ebene**, sodass eine Schneide- oder Plot-Toolchain sie einfach ignorieren kann, während deine Geometrie schneidet.

Eine gestrichelte Maßlinie wird in SVG respektiert; [DXF](export-dxf) fällt auf durchgezogen zurück.

## Referenzbilder exportieren nicht

Jedes Referenzbild, das du als Hintergrund platziert hast, ist nur eine Nachzeichenhilfe — es erscheint nie im exportierten SVG. Du bekommst nur die Vektorgeometrie, einsatzbereit. Siehe [Referenzbilder](reference-images).

## Die Ausgabe eines einzelnen Knotens exportieren

Du musst einen Knoten nicht erst auf der Zeichnung realisieren, um ihn zu exportieren. Rechtsklicke einen Knoten und wähle **Exportieren als… ▸ SVG**, um die eigene Geometrie dieses Knotens direkt aus dem Knotengraphen zu exportieren — praktisch, um ein erzeugtes Stück direkt herauszuziehen.

> [!TIP]
> Wähle SVG für die meisten Zwecke und um Kunst an andere Apps zu übergeben. Fütterst du CAD- oder CAM-Software, ist [DXF](export-dxf) meist die bessere Wahl.

## Haarlinien-Schwarz-Export

Für Schneiden und Plotten aktiviere **Haarlinien-Schwarz-Export** in den Einstellungen — er deckt sowohl **SVG als auch DXF** ab. Ist er aktiviert, verliert jeder exportierte Pfad seine Füllung, Konturfarbe und Konturstärke und kommt als einzelne dünne **schwarze Haarlinie** heraus — die Form, die ein Lasercutter oder Stiftplotter erwartet, statt deiner Bildschirmfarben. Er gilt gleichermaßen für den Export des ganzen Modells wie für [den Export eines einzelnen Knotens](#exporting-a-single-nodes-output).

## Verwandt

- [DXF exportieren](export-dxf)
- [Die .locus-Datei](locus-format)
