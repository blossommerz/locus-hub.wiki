<!-- breadcrumb -->
[Start](Home) › [Anzeige](nodes-display) › Inspizieren

‹ Zurück: [Realisieren](node-realize) | Weiter: [Arbeiten mit Clustern](clusters) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-data-box.png" width="60" alt="Inspizieren – Knotensymbol">&nbsp;&nbsp;&nbsp;Inspizieren (Knoten)</h1>

*Zeigt eine Textanzeige dessen, was hereinfließt — jeder Datentyp bekommt eine passende, typspezifische Beschreibung, und das Anklicken einer Zeile hebt dieses Stück im Modellierfenster hervor.*

<p align="center"><a href="../images/de/diagrams/node-data-box.png"><img src="../images/de/diagrams/node-data-box.png" width="334" alt="Inspizieren – Knotendiagramm"></a></p>

**Kategorie:** [Anzeige](nodes-display) · **Hinzufügen-Menü:** Anzeige ▸ Inspizieren


## Eingänge

- **Daten** (beliebig) — der als Text anzuzeigende Wert.

## Was gezeigt wird

Inspizieren passt seine Anzeige an die Art des ankommenden Werts an, egal ob Einzelwert oder Liste:

- **Zahl** — der Wert, schlicht formatiert.
- **Boolescher Wert** — `wahr` oder `falsch`.
- **Zeichenkette** — der Text in Anführungszeichen, oder `(leere Zeichenkette)`.
- **Punkt** — die `(x, y)`-Koordinaten jedes Punktes, eine pro Zeile. Ein Mehrpunkt-Wert bekommt zusätzlich eine Begrenzungsrahmen-Zusammenfassungszeile.
- **Kurve** — jede Kontur als `geschlossen`/`offen` · Segmentanzahl · Länge, und jeder Strahl als sein Startpunkt. Eine unendliche Konstruktionslinie liest sich als `unendliche Linie` und wird aus der Gesamtlänge der Zusammenfassung ausgeschlossen. Die Zusammenfassung summiert Konturanzahl, Segmentanzahl und Gesamtlänge.
- **Region** — jede Kontur als `Füllung`/`Loch` · Fläche · Kurvenanzahl. Die Zusammenfassung summiert Gruppen, Nettofläche, Bruttofläche und Lochanzahl.
- **Farbe** — Hex plus `rgb(...)`, mit einem angehängten `α`-Prozentwert, sobald die Farbe nicht vollständig deckend ist.
- **Bild** — Pixelmaße und Deckkraft-Prozentwert; die Zusammenfassung gibt seine Weltraum-Grenzen an.
- **Maß** — Typ und gemessener Wert jedes Maßes (eine Länge, ein Winkel in Grad, oder ein Radius/Durchmesser). Ein Mehrfach-Maß-Wert bekommt eine Anzahl in seiner Zusammenfassung.
- **Feld** (was [Bildabtastung](node-image-sample) ausgibt) — seine Abtastauflösung; die Zusammenfassung gibt seine Weltraum-Grenzen an, sofern eine Vorschau verfügbar ist.
- **Leer** (nichts verdrahtet, oder ein leeres Ergebnis) — ein Strich.

## Listen

Verdrahte eine Liste, und Inspizieren nummeriert jedes Element in seiner eigenen Zeile. Wenn alle Elemente denselben Typ teilen, summiert ein Zusammenfassungsblock darunter sie — Zahlen bekommen Min/Max/Summe/Mittelwert, boolesche Werte bekommen eine Wahr/Falsch-Aufteilung, andere Typen bekommen eine Anzahl. Eine Liste, die Typen mischt, wird als `gemischt` markiert, und jede Zeile ist mit dem Typ ihres eigenen Elements beschriftet.

## Klicken zum Hervorheben

Klicke eine Zeile im Körper des Inspizieren-Knotens an, um genau dieses Stück Geometrie im Modellierfenster hervorzuheben — einen Punkt aus einer Liste, eine einzelne Kontur einer Mehrkontur-Kurve, eine Region, ein Maß aus mehreren, oder ein ganzes Listenelement. Das gilt nur für geometrietragende Daten (Punkte, Kurven, Regionen, Maße, Bilder); eine Zeile mit Skalar, Farbe oder Feld hat nichts hervorzuheben.

## Ausgänge

_Siehe die Beschreibung oben._
