<!-- breadcrumb -->
[Home](Home) › DXF exportieren

‹ Zurück: [SVG exportieren](export-svg) | Weiter: [Grafiken importieren](import) ›

# Speichern, Exportieren & Dateien

<!-- /breadcrumb -->

# DXF exportieren

*Exportiere deinen Entwurf als DXF für CAD, CAM und den Maschinenaustausch.*

DXF ist das gängige Austauschformat für CAD- und CAM-Werkzeuge und viele Maschinensteuerungen. Locus kann deine Auswahl als DXF in zwei Varianten exportieren, sodass du zur Software oder Maschine auf der anderen Seite passt.

## So exportierst du

Wähle aus, was du willst, dann wähle **Datei ▸ Exportieren ▸ DXF** und eine Variante. Wie bei SVG werden nur die ausgewählten Objekte exportiert, und die Datei wird direkt auf die Festplatte geschrieben — ein natives Speichern-Panel in der Desktop-App (Finder unter macOS, Explorer unter Windows) oder ein direkter Download im Browser. Der Export erfolgt in Millimetern.

## Die zwei Varianten

- **R12** — die ältere, am weitesten kompatible Variante. Wähle sie für maximale Kompatibilität mit älterer CAD/CAM-Software und Maschinensteuerungen. Gekrümmte Pfade (Ellipsen und Bézierkurven) kommen als feine Vielpunkt-Umrisse statt echter Kurven herüber.
- **R2000** — eine neuere Variante, die Kurven **exakt** hält: Ellipsen bleiben Ellipsen, und Bézierkurven bleiben echte Splines. Wähle sie, wenn dein nachgelagertes Werkzeug modernes DXF versteht und du die glattestmögliche Geometrie willst.

> [!TIP]
> Bist du dir nicht sicher, was die empfangende Maschine akzeptiert, beginne mit **R12** — es ist die sichere, universelle Wahl. Steige auf **R2000** um, wenn Kurven mathematisch exakt bleiben müssen und du weißt, dass die andere Seite es unterstützt.

## Ebenen kommen herüber

Der Name der obersten Gruppe jedes Objekts wird zu seiner **Ebene** in der DXF-Datei. Deine Arbeit vor dem Export in benannte Gruppen zu organisieren, ergibt eine ordentliche, geschichtete Datei auf der CAD/CAM-Seite — kein Extra-Schritt nötig.

## Gruppen, Farbe und Abdeckung

Gruppen exportieren als DXF-**Blöcke** innerhalb ihrer Ebene, sodass die Datei die Hierarchie behält, die du gebaut hast. Jede Entität trägt ihre eigene **Farbe**, und Winkelwerte verwenden ein echtes Gradzeichen. Wie bei SVG kommen auch **Punkte** und **Maße** herüber — nicht nur geschlossene Formen.

**Maße** exportieren als gebackene Geometrie — Hilfslinien, Maßlinie, Werttext und gefüllte Pfeilspitzen — alle auf einer eigenen **`Annotations`**-Ebene platziert, sodass die Maschine diese Ebene beim Schneiden ignorieren kann. Pfeilspitzen sind echte gefüllte Formen (keine Marker), passend zum SVG-Export; eine gestrichelte Maßlinie fällt in DXF auf durchgezogen zurück (die Form, die LightBurn und Illustrator lesen) — behalte also Strichelung für SVG, falls du sie brauchst.

## Wann DXF statt SVG wählen

- Deine CAD- oder CAM-Software erwartet DXF (viele tun das).
- Deine Maschine oder dein CAD-Werkzeug liest DXF, aber kein SVG.
- Du willst die Geometrie auf benannte Ebenen für eine nachgelagerte Toolchain organisiert haben.

Für die meisten Zwecke und um Kunst an Illustrationswerkzeuge zu übergeben, ist [SVG](export-svg) meist einfacher. Beide kommen exakt und in Millimetern heraus — die Wahl richtet sich danach, was das andere Programm bevorzugt.

> [!NOTE]
> Du kannst auch die Geometrie eines einzelnen Knotens direkt exportieren: Rechtsklicke einen Knoten und wähle **Exportieren als… ▸ DXF (Polylinie)** oder **DXF (Spline)**, ohne ihn zuerst auf der Zeichnung zu realisieren.

## Haarlinien-Schwarz-Export

Die Einstellungsoption **Haarlinien-Schwarz-Export** gilt auch für DXF wie für SVG: ist sie aktiviert, kommt jede exportierte Entität als einzelne dünne schwarze Linie ohne Füllung oder Stärke heraus — die Form, die ein Schneidegerät oder Plotter erwartet. Siehe [Haarlinien-Schwarz-Export](export-svg#hairline-black-export).

## Verwandt

- [SVG exportieren](export-svg)
- [Grafiken importieren](import)
