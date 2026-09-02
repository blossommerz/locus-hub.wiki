<!-- breadcrumb -->
[Home](Home) › Grafiken importieren

‹ Vorheriges Thema: [DXF exportieren](export-dxf) | Nächstes Thema: [Versionierung](versioning) ›

# Speichern, Exportieren & Dateien

<!-- /breadcrumb -->

# Grafiken importieren

*Bringe vorhandene SVG-Vektorgrafiken als Locus-Geometrie in einen Entwurf, auf der du weiterbauen kannst.*

Du kannst vorhandene Vektorgrafiken in einen Entwurf ziehen und sie als echte Locus-Geometrie behandeln — etwas, worauf du aufbauen, woran du einrasten und neben deiner eigenen Konstruktion bauen kannst.

## SVG importieren

Wähle **Datei ▸ Importieren ▸ SVG** (auch aus der Befehlspalette als *Importieren: SVG-Datei…* verfügbar). Die Pfade der Grafik kommen als Locus-Geometrie herein: Linien bleiben Linien, Kreise und Kreisbögen kommen exakt herüber, und Bézierkurven kommen als echte Kurven herein.

Der Import wird beim Landen ins Bild eingepasst, und eine kurze Meldung berichtet, wie viele Formen hereinkamen und ob etwas angenähert werden musste.

### Import mit voller Präzision

Koordinaten aus der Grafik werden mit **voller Präzision** übernommen — die Punkte entlang jeder Kurve werden nie gerundet. Das ist wichtig für enge, ineinandergreifende Muster: Ecken, die zusammentreffen sollten, treffen sich auch nach dem Import noch exakt, sodass an den Nähten nichts auseinanderdriftet.

> [!NOTE]
> Ein wirklich elliptischer oder gedrehter Bogen ist der einzige Fall, der nicht als exakte Kurve herüberkommen kann — er kommt stattdessen als feiner Mehrpunkt-Umriss herein, und die Import-Meldung teilt dir mit, wenn das passiert ist.

### Ebenen werden zu Gruppen

SVG-Ebenen bleiben erhalten. Jede Ebene (und jede verschachtelte Unterebene) kommt als **benannte Gruppe** herein, mit erhaltener Verschachtelung, und der gesamte Import wird in eine Gruppe verpackt, die nach der Datei benannt ist. So bleibt ein mehrschichtiges Stück genauso organisiert, wie es erstellt wurde, und du kannst es bei Bedarf entgruppieren, um flach zu arbeiten.

### Auf importierter Grafik aufbauen

Importierte Pfade sind nicht nur eine statische Vorlage — sie nehmen an deiner Konstruktion teil:

- Jeder definierende Scheitelpunkt der Grafik erhält einen **Referenzpunkt**, an dem du einrasten und darauf aufbauen kannst (Segmente, Kreise, Mittelpunkte, Schnittpunkte und so weiter). Diese Punkte sind standardmäßig ausgeblendet, um Unordnung zu vermeiden, aber sie sind real — schalte die Sichtbarkeit eines Pfads um, um sie sichtbar zu machen.
- Du kannst **explizite Schnittpunkte** zwischen einem importierten Pfad und deiner eigenen Konstruktionsgeometrie bilden, genau wie du zwei beliebige Objekte schneidest. Wähle den Pfad und das andere Objekt aus und platziere den Schnittpunkt dort, wo sie sich kreuzen.

> [!TIP]
> Das Importieren von Grafiken formt sie nicht um — die Pfade kommen gebacken herein. Nutze die Referenzpunkte und Schnittpunkte, um *um* die Grafik herum und *von* ihr ausgehend zu konstruieren, statt die eigenen Kurven der Grafik zu bearbeiten.

## DXF importieren

> [!CAUTION]
> **Am Build prüfen**
> Der DXF-**Import** ist geplant, aber nicht bestätigt gebaut. Der DXF-*Export* funktioniert bereits heute (siehe [DXF exportieren](export-dxf)), und der DXF-Import steht auf der Roadmap, ist aber zum Zeitpunkt dieses Textes möglicherweise in deiner Version nicht verfügbar. Prüfe im Info-Fenster deine Version und bestätige gegen den aktuellen Build, bevor du dich darauf verlässt. Um jetzt externe Grafik hereinzuholen, nutze den **SVG-Import** oben.

## Rasterbilder

Um ein Foto oder einen Scan als Nachzeichen-Vorlage statt als Geometrie zu platzieren, nutze stattdessen ein [Referenzbild](reference-images) — diese sind zum Nachzeichnen gedacht und werden nie zu schneidbaren Pfaden.

## Siehe auch

- [SVG exportieren](export-svg)
- [Speichern & Öffnen](save-open)
