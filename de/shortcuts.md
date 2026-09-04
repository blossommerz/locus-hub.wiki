<!-- breadcrumb -->
[Home](Home) › Tastaturkürzel

‹ Zurück: [Sprache & Internationalisierung](internationalization) | Weiter: [Menüreferenz](menus) ›

# Referenz

<!-- /breadcrumb -->

# Tastaturkürzel

*Die Tastaturkürzel für die Fenster Modellieren und Knoten.*

Locus hat zwei Fenster — Modellieren (die Zeichenleinwand) und Knoten (der Knotengraph-Editor) — und viele Kürzel sind spezifisch für eines davon. Werkzeugbuchstaben und Löschen wirken auf den Bereich, den du zuletzt angeklickt hast.

> [!NOTE]
> **Unter Windows** benutze **Strg**, wo die Tabellen unten **⌘** zeigen, und **Alt**, wo sie **⌥** zeigen. Alles andere ist gleich.

> [!CAUTION]
> **Gegen den Build prüfen**
> Kürzel entwickeln sich zwischen Versionen weiter. Die App-Menüs zeigen immer die aktuellen Tastenäquivalente neben jedem Befehl — behandle die Menüs als Quelle der Wahrheit, wenn ein Kürzel hier nicht übereinstimmt.

## Modellierfenster

| Kürzel | Aktion |
|---|---|
| `V` / `P` / `L` / `C` | Werkzeuge wechseln (Auswählen, Punkt, Linie, Kreis) |
| `Esc` | Aktuelle Aktion abbrechen oder Auswahl aufheben |
| `Return` / `Enter` | Den letzten Zeichenbefehl wiederholen — übersteht Esc. Rechtsklick auf leere Zeichenfläche macht dasselbe. Siehe [Den letzten Befehl wiederholen](canvas#repeating-the-last-command) |
| `Delete` / `Backspace` | Auswahl löschen |
| `⌘A` | Alles auswählen |
| `⌘I` | Auswahl umkehren |
| `⌘G` | Ausgewählte Objekte gruppieren |
| `⌘⇧G` | Ausgewählte Gruppe auflösen |
| `⌘Z` / `⌘⇧Z` | Rückgängig / Wiederholen |
| `⌘N` / `⌘O` | Neues Dokument / Dokument öffnen |
| `⌘S` / `⌘⇧S` | Speichern (an Ort und Stelle) / Speichern unter… |
| `⌘Q` | Locus Studio beenden — fragt zuerst nach, falls ungespeicherte Änderungen vorliegen (funktioniert aus beiden Fenstern) |
| `⌘D` | Auswahl als saubere, losgelöste Kopie duplizieren |
| `⌘Y` | [Schematischen Modus](canvas#schematic-mode) umschalten — graue Platzhalterfüllungen + Haarlinien-Umrisse |
| `⌘;` | Alle Hilfslinien ein-/ausblenden |
| `⌘⇧;` | Alle Hilfslinien sperren/entsperren |
| `⌘9` | Auf Fenster zoomen — die gesamte Geometrie ins Bild einpassen |
| `⌘0` | Zoom auf 100 % zurücksetzen |
| `⌘8` | Auf Auswahl zoomen |
| `⌘=` / `⌘-` | Vergrößern / Verkleinern |
| Pfeiltasten | Ausgewählte freie Punkte bewegen |
| Shift + Pfeil | Zehnmal so weit bewegen |
| Shift (während des Zeichnens) | Die gezeichnete Form einschränken |

> [!NOTE]
> Alles-auswählen und Auswahl-umkehren sind unterdrückt, während du in ein Wertfeld tippst, damit sie nicht mitten in der Bearbeitung auslösen.

> [!NOTE]
> **Windows-Hinweis:** Auf Fenster zoomen lag früher auf Strg+Umschalt+0, aber Windows reserviert diese Kombination auf Betriebssystemebene. Es liegt jetzt auf **Strg+9** auf jeder Plattform, sodass es immer funktioniert.

## Knotenfenster

| Kürzel | Aktion |
|---|---|
| `⌘G` / `⌘⇧G` | Hintergrundgruppe erstellen / auflösen |
| `⌘U` / `⌘⇧U` | Vorgelagert / nachgelagert entlang der Kabel auswählen |
| `⌘L` | Layout aufräumen (Knotengraph automatisch anordnen) |
| `⌘C` / `⌘V` | Knoten kopieren / einfügen |
| `⌘A` | Alle Knoten auswählen |
| `⌘D` | Ausgewählte Knoten duplizieren |
| `⌘F` | Einen Knoten suchen (öffnet die Suchpalette) |
| `⌘Z` / `⌘⇧Z` | Rückgängig / Wiederholen (eigener Verlauf, getrennt vom Modellieren) |
| `⌘9` | Auf Fenster zoomen — den gesamten Knotengraph ins Bild einpassen |
| `⌘0` | Zoom auf 100 % zurücksetzen |
| `⌘=` / `⌘-` | Vergrößern / Verkleinern |
| `Tab` / `⇧Tab` | Durch bearbeitbare Wertfelder vor-/zurückgehen |
| Alt-Klick auf ein Kabel | Einen Wegpunkt hinzufügen, um das Kabel umzuformen |

> [!TIP]
> Das Knotenfenster führt seinen eigenen Rückgängig-Verlauf, unabhängig vom Modellierfenster. Rückgängig in einem Bereich berührt den anderen nie.

## Tastendruck-Anzeige (Videoaufnahmemodus)

Schalte den **Videoaufnahmemodus** in [Einstellungen…](preferences#video) ein, und Locus zeigt jede Modifikator-Tastenkombination, die du drückst — Tastenkappen plus Befehlsname — als Chip nahe dem unteren Fensterrand, für Screencasts und Tutorials. Es ist eine reine Überlagerung: Sie fängt den Tastendruck nie ab, sodass alles oben mit ihr eingeschaltet weiterhin genau gleich funktioniert. Siehe [Einstellungen](preferences#video) für den Schalter und die zugehörige Maustasten-Anzeige.
