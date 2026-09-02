<!-- breadcrumb -->
[Home](Home) › Aufräumen

‹ Zurück: [Regionen & Boolesche Operationen](regions-booleans) | Weiter: [Verschweißen & Nähte](weld-seams) ›

# Modellieren — Bearbeiten

<!-- /breadcrumb -->

# Aufräumen

*Entferne die Nadeln, Spitzen und Splitter, die Versätze und Boolesche Zuschnitte entlang einer Grenze hinterlassen.*

Wenn du ein dichtes Muster baust, indem du ein Motiv versetzt und dann an eine Umrandung zuschneidest, kann die Grenze winzige Fehler aufsammeln — haardünne Barthaare, nadelartige Spitzen und Splitter mit nahezu null Fläche. Aufräumen entfernt sie, damit die Form solide füllt und sauber exportiert.

## Woher diese Artefakte kommen

Sie sind nicht in deiner ursprünglichen Zeichnung — sie entstehen dort, wo Operationen in ungünstigen Winkeln aufeinandertreffen.

- Ein **runder Versatz**, gefolgt von einem beinahe-tangentialen Booleschen Zuschnitt, ist der klassische Fall: an jeder Bandspitze läuft die Versatzkante ein wenig über die Ecke hinaus, und ein kurzer Stummel läuft an ihr zurück. Das ist eine **Überschuss-Nadel**.
- Eine Verbindung, bei der zwei Kanten sich fast, aber nicht ganz treffen, hinterlässt ein **Barthaar** — einen Scheitel, der um Haaresbreite von der Linie absteht, auf der er sitzen sollte.
- Ein Zuschnitt, der eine Form auf einen Splitter herunterschneidet, hinterlässt einen **Splitter** — eine Kontur mit echtem Umriss, aber fast keiner Fläche.

Bleiben sie stehen, verursachen sie sichtbare Zacken und, schlimmer noch, sie können eine Grenze hinterlassen, die nicht ganz geschlossen ist — was eine Füllung dazu bringt, die Form ganz fallenzulassen, statt sie zu füllen. Im Ergebnis zeigt sich das als Schuppen oder Bänder, die einfach nicht füllen — es lohnt sich also, das vor dem Export zu bereinigen.

## Was Aufräumen macht

Aufräumen führt eine Reihe von Durchläufen über jede geschlossene Kontur aus. Du kannst jeden davon einzeln umschalten und seine Empfindlichkeit einstellen.

- **Punkte verschweißen** rastet Verbindungs-Scheitel, die innerhalb deiner Toleranz liegen, auf einen einzigen gemeinsamen Punkt ein und lässt jede Kante fallen, die dabei auf nichts zusammenfällt. Bogen-Endpunkte werden neu um ihr eigenes Zentrum und ihren Radius angepasst, sodass ein Bogen ein echter Bogen bleibt.
- **Spitzen entfernen** findet eine Verbindung, an der die beiden Kanten die Richtung umkehren — eine echte Ecke kehrt nie in sich selbst zurück. Ein kurzes Barthaar wird zu einer geraden Brücke; eine Überschuss-Nadel wird auf eine gemeinsame Ecke neu gesetzt, und der Stummel wird fallengelassen, was die Ecke quadratisch macht.
- **Min. Fläche** lässt jede geschlossene Kontur fallen, deren wahre Fläche (gemessen mit ihren Bögen berücksichtigt, nicht nur ihren Ecken) unter den von dir gesetzten Schwellwert fällt — das ist es, was Splitter entfernt, ohne echte dünne Bänder zu berühren.
- **Spitzen stumpfen** fast eine wirklich scharfe Spitze zu einer flachen Kappe ab. Es ist **standardmäßig aus** und selten nötig — lass es aus, außer du willst gezielt scharfe Spitzen gekappt haben.
- Ein letzter Durchlauf **schließt jede verbleibende Lücke** mit einem Mikrosegment, sodass jede Kontur wasserdicht herauskommt — das lässt sie unter jeder Füllregel solide füllen, nicht nur unter einfachen.

Die Durchläufe laufen in dieser Reihenfolge, sodass eine Verschweißung die Verbindungen ordnet, bevor die Spitzenentfernung Ecken neu setzt und Min. Fläche den Rest bereinigt.

> [!TIP]
> Starte mit den Standardwerten — Punkte verschweißen, Spitzen entfernen und Min. Fläche an, Spitzen stumpfen aus. Diese Kombination behandelt den Fall Versatz-dann-Zuschnitt. Greife nur dann zu Toleranz- und Flächenwerten, wenn ein bestimmter Fehler übrig bleibt oder ein echtes Detail gefressen wird.

> [!CAUTION]
> **Gegen den Build prüfen**
> Min. Fläche entfernt ganze winzige Konturen nach Fläche — setzt du sie zu hoch, kannst du kleine Musterelemente verlieren, die du behalten wolltest. Erhöhe sie schrittweise und beobachte, was verschwindet.

## Ein verwandter Befehl: Zusammenfallende Punkte verschmelzen

Getrennt von der Artefakt-Bereinigung gibt es einen Befehl **Aufräumen: Zusammenfallende Punkte verschmelzen**, der übereinanderliegende Punkte zu einem konsolidiert und alles, was auf sie verwies, neu verknüpft. Er überspringt jede Verschmelzung, die eine Form zerstören würde (ein Segment auf Länge null zusammenfallen zu lassen oder das Zentrum eines Kreises mit dem Kreis zu verschmelzen), sodass er sicher auf einer Konstruktion ausgeführt werden kann, die verstreute doppelte Punkte angesammelt hat.
