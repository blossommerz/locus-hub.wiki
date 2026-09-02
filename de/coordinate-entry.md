<!-- breadcrumb -->
[Home](Home) › Koordinaten eingeben

‹ Zurück: [Punkte](points) | Weiter: [Linien, Strahlen & Segmente](lines) ›

# Modellieren — Zeichnen

<!-- /breadcrumb -->

# Koordinaten eingeben

*Lege einen Punkt an exakten Koordinaten ab, indem du sie in die Befehlspalette tippst — in deinen eigenen Einheiten, absolut oder relativ.*

Manchmal weißt du genau, wohin ein Punkt gehört. Statt zu klicken und ihn dann im Ebenen-Bedienfeld zu korrigieren, tippe die Koordinaten direkt in die Modellier-**Befehlspalette**.

## Einen Punkt per Koordinaten platzieren

Mit fokussiertem Modellierfenster öffne die Befehlspalette und tippe ein Zahlenpaar, getrennt durch ein **Komma oder ein Leerzeichen**:

```
40, 25
```

Locus bietet einen Befehl **Neuer Punkt (40, 25)** an; drücke **Enter**, und er legt dort einen freien Punkt ab und wählt ihn aus — ein Rückgängig-Schritt.

## Deine Einheiten, nicht Millimeter

Die Zahlen werden in deiner **aktuellen Anzeigeeinheit** (eingestellt in den [Einstellungen](preferences)) gelesen und für dich umgerechnet. Locus speichert alle Geometrie intern in **Millimetern**, aber du musst nie in mm denken, außer das ist deine Arbeitseinheit — tippe `1, 0.5` in Zoll, und du bekommst einen Punkt einen Zoll rüber, einen halben Zoll hoch. Die Vorschau zeigt die Einheit, damit du bestätigen kannst.

## Relativ zu einem ausgewählten Punkt

Wähle zuerst einen einzelnen Punkt aus, dann leite die Eingabe mit **`+`** oder **`−`** ein, und Locus liest das Paar als **Versatz** von diesem Punkt:

- Ausgewählter Punkt bei (0,5, 0,5), tippe `+0.1, 0.5` → ein neuer Punkt bei (0,6, 1,0).

Ist **kein** einzelner Punkt ausgewählt, ist ein führendes Vorzeichen nur eine negative Koordinate — `-5, 3` erzeugt weiterhin einen absoluten Punkt bei (−5, 3).

> [!TIP]
> Da die Kurzform mit einem Vorzeichen oder einem Dezimalpunkt beginnen kann, **öffnet sich die Palette auch bei `.`, `+` und `−`**, ebenso wie bei Buchstaben und Ziffern. Fang einfach an, die Koordinate zu tippen — du musst die Palette nicht erst öffnen.

## Einen bereits platzierten Punkt bewegen

Um einen bestehenden Punkt neu zu positionieren, klappe seine Zeile im Ebenen-Bedienfeld auf und bearbeite seine **X-/Y**-Felder — die akzeptieren Arithmetik, nicht nur eine bloße Zahl: `+`, `−`, `*` und `/`, mit normaler Vorrangregelung (sodass `10*2+5` als 25 gelesen wird). Dieselben Ausdrücke funktionieren in Knoten-Zahleneingängen. Siehe [Punkte](points).

> [!NOTE]
> **Millimeter sind die interne Einheit.** Alles, was du in ein einheitentragendes Feld tippst — hier, die X-/Y-Felder im Ebenen-Bedienfeld, und Knoten-Zahleneingänge — wird zur Speicherung in Millimeter umgerechnet und zum Lesen zurück in deine Anzeigeeinheit. Wenn eine Zahl jemals um einen Einheitenumrechnungsfaktor daneben aussieht, prüfe deine Arbeitseinheit in den Einstellungen.

## Verwandt

- [Punkte](points) · [Einstellungen](preferences)
