<!-- breadcrumb -->
[Home](Home) › Menü-Referenz

‹ Vorheriges Thema: [Tastenkombinationen](shortcuts) | Nächstes Thema: [Datentyp-Referenz](data-types) ›

# Referenz

<!-- /breadcrumb -->

# Menü-Referenz

*Ein Guide zur nativen Menüleiste, die sich je danach ändert, ob das Modellier- oder das Knotenfenster fokussiert ist.*

Locus nutzt eine standardmäßige **native Menüleiste** — oben am Bildschirm auf macOS oder quer über das Fenster auf Windows — und sie ist **kontextsensitiv**: Die Menüs folgen dem jeweils fokussierten Fenster. Klicke ins Modellierfenster, und du bekommst die Modellier-Menüs; klicke ins Knotenfenster, und die Leiste wechselt zu den Knoten-Menüs.

## Modellier-Menüs

Wenn das Modellierfenster fokussiert ist, liest sich die Menüleiste:

**App · Datei · Bearbeiten · Ansicht · Zeichnen · Konstruieren · Kombinieren · Transformieren · Auswählen · Fenster**

Ein paar Dinge, die es zu wissen lohnt:

- **Datei lebt nur auf der Modellier-Seite.** Speichern, Öffnen und Exportieren passieren alle von hier — das Knotenfenster hat kein Datei-Menü.
- **Das App-Menü** (das „Locus Studio"-Menü) enthält **Einstellungen…** und direkt darunter **Farbthemen…** — der Akzentfarben-Wähler. Siehe [Einstellungen](preferences) und [Farbthemen](themes).
- **Zuletzt geöffnet** unter Datei lässt dich zu kürzlich bearbeiteten Entwürfen zurückspringen.
- **Zeichnen, Konstruieren und Kombinieren** enthalten die Zeichen- und Geometriewerkzeuge (Punkte, Linien, Kreise, Bögen, Rechtecke; Senkrechte, Mittelpunkte, Schnittpunkte; Regionen, Füllungen und Boolesche). Zeichnen enthält auch die Werkzeuge für [Zirkel & Lineal](compass-straightedge).
- **Auswählen** sammelt die Auswahlbefehle — Alles auswählen, Auswahl aufheben, Umkehren und das „Gleiche"-Untermenü, um alles auszuwählen, was sich Typ, Farbe, Quelle oder Radius teilt.

## Knoten-Menüs

Wenn das Knotenfenster fokussiert ist, ist die Leiste kürzer. Sie beginnt mit dem **Ansicht**-Menü, gefolgt von acht **Hinzufügen**-Menüs, die die verfügbaren Knoten nach Kategorie gruppieren — die Palette der Bausteine, die du in den Knotengraphen ziehst. Jedes Hinzufügen-Menü sammelt eine verwandte Familie von Knoten, sodass du danach browsen kannst, was ein Knoten tut, statt eine lange Liste zu durchsuchen.

Weil es auf dieser Seite kein Datei-Menü gibt, bleiben Speichern und Exportieren beim Modellierfenster, auch während du einen Knotengraphen baust — klicke einfach zurück ins Modellierfenster, wenn du sie brauchst.

## Rückgängig und Wiederholen

Das **Bearbeiten-Menü** in beiden Fenstern zeigt Rückgängig und Wiederholen, und jeder Eintrag benennt den genauen Schritt, den er betrifft — zum Beispiel **Gruppieren rückgängig**, **Verschieben rückgängig** oder **Knoten hinzufügen wiederholen**. Der Name aktualisiert sich, während du arbeitest, sodass du immer weißt, was gerade rückgängig gemacht wird, bevor du es bestätigst.

Weil die beiden Fenster getrennte Verläufe führen, spiegelt das Bearbeiten-Menü das jeweils fokussierte Fenster wider. Machst du etwas auf der Zeichenfläche rückgängig, macht es Arbeit auf der Zeichenfläche rückgängig; machst du im Knotengraphen rückgängig, macht es Knotengraph-Arbeit rückgängig — die beiden kreuzen sich nie.

Ein Menüeintrag wird ausgegraut, wenn auf dieser Seite nichts mehr rückgängig zu machen oder zu wiederholen ist, sodass ein nicht verfügbarer Befehl ein Signal ist, kein Bug.

> [!NOTE]
> Weil die Menüleiste dem fokussierten Fenster folgt, kann dieselbe Tastenkombination je nach Arbeitsort Unterschiedliches tun. Im Zweifel wirf einen Blick nach oben auf die Menüleiste, um zu bestätigen, welches Fenster aktiv ist.

> [!TIP]
> Die neben jedem Menübefehl angezeigten Tastenkombinationen sind die aktuellen, verbindlichen für deine Version — eine praktische Möglichkeit, eine Tastenkombination zu lernen oder zu überprüfen.

## Hilfe-Menü

Jedes Fenster trägt ein **Hilfe**-Menü, immer das rechte äußerste. **Hilfe ▸ Öffnen** (oder **F1**, oder **⌘?** — ⌘⇧/, die macOS-Standard-Hilfetaste) öffnet den eingebauten **Offline-Dokumentationsbetrachter** — eine durchsuchbare Kopie dieses Wikis, direkt in der App, sodass du etwas nachschlagen kannst, ohne Browser oder Verbindung. Links, die aus der Dokumentation herausführen, öffnen sich in deinem System-Browser oder Mail-Programm. Du kannst auch **jede Werkzeugschaltfläche rechtsklicken**, um direkt zur Hilfeseite dieses Werkzeugs zu springen.

## Menü-für-Menü-Referenz

Jedes Modellier-Menü hat seine eigene Seite mit jedem Befehl, seinem Icon und einem Link in den Guide, der ihn behandelt:

[Datei](menu-file) · [Bearbeiten](menu-edit) · [Ansicht](menu-view) · [Zeichnen](menu-draw) · [Konstruieren](menu-construct) · [Kombinieren](menu-combine) · [Transformieren](menu-transform) · [Auswählen](menu-select) · [Fenster](menu-window)
