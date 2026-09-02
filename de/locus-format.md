<!-- breadcrumb -->
[Home](Home) › Die .locus-Datei

‹ Vorheriges Thema: [Feldbewusste Knoten](field-nodes) | Nächstes Thema: [Speichern & Öffnen](save-open) ›

# Speichern, Exportieren & Dateien

<!-- /breadcrumb -->

# Die .locus-Datei

*Was Locus Studio in einem gespeicherten Entwurf speichert, und warum er sich exakt so wieder öffnet, wie du ihn verlassen hast.*

Ein Locus-Entwurf speichert in eine einzelne, in sich geschlossene Datei. Eine Datei enthält alles über den Entwurf — nichts lebt in einer Begleitdatei oder einer separaten Bibliothek, die du daneben aufbewahren musst.

## Was drin ist

Eine `.locus`-Datei speichert drei Dinge zusammen:

- **Deine Konstruktion** — jeder Punkt, jede Linie, jeder Kreis, Bogen, jede Region und jedes Boolesche, das du gezeichnet hast, genau so, wie es platziert wurde.
- **Deinen Knotengraphen** — die Generator-Seite des Entwurfs: die Knoten und die Kabel zwischen ihnen.
- **Die Bridge zwischen ihnen** — die Verknüpfungen, die festhalten, welcher Knotenausgang welches Stück Geometrie auf der Zeichnung erzeugt hat.

Weil alle drei zusammen reisen, ist ein gespeicherter Entwurf für sich vollständig. Du kannst ihn verschieben, sichern oder an eine andere Maschine weitergeben, und er öffnet sich wieder als ein intaktes Dokument.

## Neuauswertung beim Öffnen

Alles, was deine Knoten erzeugen, wird beim Öffnen der Datei neu berechnet. Das gespeicherte Ergebnis siehst du sofort, aber der Knotengraph wertet neu aus, sodass der Entwurf in dem Moment, in dem er lädt, wieder live ist — bereit zum Anpassen, nicht eingefroren.

Deshalb kommt ein erzeugtes Muster auch nach Bearbeitungen an anderer Stelle im Knotengraphen wieder korrekt zurück: Die Datei merkt sich das Rezept, nicht nur das Bild.

## Die Dateiendung

Neue Entwürfe speichern mit der Endung **`.locus`**.

Ältere Entwürfe, die als **`.locus.json`** gespeichert wurden, öffnen sich weiterhin normal — du musst sie nicht konvertieren. Wenn du so eine Datei erneut speicherst, behalte den Namen, den du bevorzugst; beide werden erkannt.

> [!TIP]
> Behandle die `.locus`-Datei als das Original. Exporte wie SVG oder DXF sind einseitige, abgeflachte Momentaufnahmen für die Ausgabe — sie tragen deine Konstruktion oder deinen Knotengraphen nicht zurück. Behalte die `.locus`-Datei, wenn du den Entwurf später bearbeiten willst. Siehe [SVG exportieren](export-svg) und [DXF exportieren](export-dxf).

## Siehe auch

- [Speichern & Öffnen](save-open)
- [Versionierung](versioning)
