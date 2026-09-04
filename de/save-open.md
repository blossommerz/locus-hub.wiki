<!-- breadcrumb -->
[Home](Home) › Speichern & Öffnen

‹ Zurück: [Die .locus-Datei](locus-format) | Weiter: [SVG exportieren](export-svg) ›

# Speichern, Exportieren & Dateien

<!-- /breadcrumb -->

# Speichern & Öffnen

*Locus-Designs aus dem Datei-Menü erstellen, öffnen, speichern und zusammenführen.*

Alle Dateibefehle leben im **Datei-Menü** auf der Modellier-Seite des Fensters. Von dort startest du neue Designs, öffnest alte erneut, speicherst deine Arbeit und ziehst ein anderes Design in das hinein, das du gerade bearbeitest.

## Die Grundlagen

- **Neu** (**⌘N**) — ein frisches, leeres Design starten.
- **Öffnen** (**⌘O**) — ein bestehendes `.locus`-Design laden.
- **Speichern** (**⌘S**) — dein aktuelles Design zurück in seine Datei an Ort und Stelle schreiben.
- **Speichern unter** (**⇧⌘S**) — eine Kopie unter neuem Namen schreiben, das Original unangetastet lassen.

In der Desktop-App öffnen diese die nativen Standard-Dateipanels — Finder unter macOS, Explorer unter Windows — sodass sich Speichern und Öffnen wie in jedem anderen Programm anfühlen: Du wählst den Ordner und den Namen selbst, überall auf deiner Festplatte.

## Schutz vor ungespeicherten Änderungen

Locus lässt **Neu**, **Öffnen**, das Schließen eines Fensters oder das Beenden (**⌘Q**) nie still ungespeicherte Arbeit verwerfen — jedes hält an und fragt zuerst nach, wenn das aktuelle Design ungespeicherte Änderungen hat:

- **Neu** bietet die volle **Speichern / Verwerfen / Abbrechen**-Auswahl: **Speichern** schreibt deine Arbeit zuerst, **Verwerfen** löscht das Design ohne zu speichern, und **Abbrechen** bricht ab und lässt alles, wie es war.
- **Öffnen** fragt ein einfacheres Ja/Nein — fortfahren und die ungespeicherten Änderungen verwerfen, oder abbrechen und beim aktuellen Design bleiben — da du dabei bist, eine andere Datei über sie zu laden.
- Das Schließen eines Fensters oder das Beenden der App führt ebenfalls die oben beschriebene volle **Speichern / Verwerfen / Abbrechen**-Aufforderung aus.

Im abgekoppelten Knoten-Fenster (das keine eigene Datei zum Speichern hat) fällt **Neu** auf eine einfache Verwerfen-Bestätigung zurück — die volle Speichern-Option lebt im Modellier-/Hauptfenster, dem das Dokument gehört.

## Dateioperationen häufen den Rückgängig-Verlauf nicht an

Ein neues Design zu starten oder eines zu öffnen setzt den Rückgängig-Verlauf zurück, statt ihn zu ergänzen — sodass **Rückgängig** nach einem Öffnen oder Neu nie teilweise ins *vorherige* Design zurückwirkt. Jede Datei, die du öffnest, beginnt mit einer sauberen Weste sowohl im Modellier- als auch im Knoten-Rückgängig-Verlauf.

## Autospeichern & Wiederherstellung

Locus führt ein Hintergrund-Sicherheitsnetz für die Zeiten, in denen etwas schiefgeht. Alle paar Momente schreibt es einen **Wiederherstellungs-Schnappschuss** deiner aktuellen Arbeit abseits des Hauptwegs. Dieser Schnappschuss berührt **nicht** deine echte `.locus`-Datei — es ist ein separates Backup, still geschrieben, während du arbeitest, sodass sich deine gespeicherte Datei nur ändert, wenn *du* speicherst.

Wie oft der Schnappschuss geschrieben wird, legt die Einstellung **Autospeicher-Intervall** in den Einstellungen fest, **standardmäßig 120 Sekunden**. Siehe [Einstellungen](preferences). Autospeichern ist eine **lizenzierte Funktion** — es läuft, wenn deine Kopie von Locus lizenziert ist.

Wenn die App jemals unerwartet beendet wird oder abstürzt, **bietet der nächste Start an**, die wiederhergestellte Arbeit zurückzuholen, sodass ein Stromausfall oder eine hängende Sitzung dich nicht die letzten paar Minuten kostet.

> [!IMPORTANT]
> Wiederherstellung ist ein Sicherheitsnetz, kein Ersatz fürs Speichern. Der Schnappschuss hilft nur nach einem Absturz, und nur wenn die Funktion lizenziert ist und läuft — speichere deine Arbeit weiterhin mit **⌘S**, während du arbeitest.

## Zuletzt geöffnet

Das Datei-Menü führt eine Liste **Zuletzt geöffnet** der Designs, die du kürzlich geöffnet hast, neueste zuerst. Es ist der schnellste Weg zurück in das, woran du gerade gearbeitet hast, und findet diese Dateien, wo auch immer sie gespeichert wurden.

## Anhängen — ein anderes Design zusammenführen

**Datei ▸ Anhängen…** bringt den Inhalt eines anderen gespeicherten `.locus`-Designs *in* das Dokument, das du bereits geöffnet hast, statt es zu ersetzen. Das eintreffende Design kommt in seine eigene Gruppe verpackt an, benannt nach der Datei, sodass es ordentlich und leicht als Einheit zu verschieben oder zu löschen bleibt.

Ein paar Dinge, die wissenswert sind:

- Handgezeichnete, punktbasierte Geometrie kommt **live und editierbar** herein — du kannst sie weiter anpassen.
- Von Knoten erzeugte Geometrie kommt **eingefroren in ihrer aktuellen Form** herein — der Knotengraph des anderen Designs wird nicht importiert, nur die entstehende Geometrie (genauso wie das Importieren eines SVG Umrisse bringt, kein Rezept).
- Wenn eintreffende Namen mit Objekten kollidieren, die du bereits hast, bekommt das ganze angehängte Design ein einziges Nummernsuffix, damit nichts kollidiert — deine bestehende Arbeit wird nie umbenannt oder gestört.

Anhängen ist ein einzelner Rückgängig-Schritt, und die neue Gruppe ist ausgewählt, wenn sie landet, sodass du sie sofort neu positionieren kannst.

> [!TIP]
> Anhängen ist der Weg, um ein Komposit aus Teilen zu bauen — ziehe ein Motiv herein, das du früher gespeichert hast, und ordne es neben deiner aktuellen Konstruktion an. Es ist das `.locus`-Gegenstück zum [Importieren von SVG-Kunstwerk](import).

## In der Browser-Entwicklungsversion

Wenn du Locus in einem Browser statt der Desktop-App ausführst, gibt es keine nativen Dateipanels. Stattdessen speichert die App in einen lokalen Projektordner und listet deine gespeicherten Designs nach Namen im Datei-Menü auf, wo Speichern, Neu und Öffnen von dieser Liste aus funktionieren. Anhängen funktioniert genauso, mit seiner eigenen Liste neben Öffnen.

## Verwandte Themen

- [Die .locus-Datei](locus-format)
- [Kunstwerk importieren](import)
