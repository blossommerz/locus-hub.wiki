<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › PlatzierenVariante

‹ Vorherige: [Platzieren](node-place) | Nächste: [DrehenVariante](node-rotatevariant) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-placevariant.png" width="60" alt="PlatzierenVariante-Knotensymbol">&nbsp;&nbsp;&nbsp;PlatzierenVariante (Knoten)</h1>

*Stempelt ein Mitglied einer Sammlung auf jeden Ort, gewählt per Index (0-basiert, umlaufend).*

<p align="center"><a href="../images/de/diagrams/node-placevariant-effect.png"><img src="../images/de/diagrams/node-placevariant-effect.png" width="540" alt="PlatzierenVariante-Effekt: eine 3-Mitglieder-Sammlung (Dreieck, Quadrat, Fünfeck, indiziert 0-1-2), ein Mitglied pro Ort auf einem 3×2-Raster gestempelt, der Index läuft um, sodass jeder Ort eine andere Variante erhält."></a></p>

<p align="center"><a href="../images/de/diagrams/node-placevariant.png"><img src="../images/de/diagrams/node-placevariant.png" width="334" alt="PlatzierenVariante-Knotendiagramm"></a></p>

Verdrahte ein Zufall-Pro-Punkt-Feld in Index für eine andere Variante pro Ort (eine Kachel pro Gitterzelle); eine einfache Zahl gibt jedem Ort dasselbe Mitglied. Drehung/Skalieren nehmen jeweils eine Zahl oder ein Wert-Feld, abgetastet, wo die Kopie landet

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ PlatzierenVariante


## Eingänge

- **Sammlung** (beliebig) — die Menge der Mitglieder, aus der ausgewählt wird.
- **Punkte** (Punkt) — die Zielorte; auf jedem landet ein Mitglied.
- **Index** (beliebig) — welches Mitglied gestempelt wird (0-basiert, umlaufend); eine Zahl, ein Feld für eine Pro-Ort-Ziehung, oder eine **Liste** (ein Index pro Ort).
- **Basispunkt** (Punkt) — die Stelle am gewählten Mitglied, die auf jedem Ort landet; Standard ist sein Schwerpunkt.
- **Drehung°** (beliebig) — Drehung um die Basis vor dem Verschieben; eine Zahl, ein Wert-Feld, abgetastet, wo die Kopie landet, oder eine **Liste** (eine pro Kopie).
- **Skalieren** (beliebig) — Größenänderung um die Basis vor dem Verschieben; eine Zahl, ein Wert-Feld, abgetastet, wo die Kopie landet, oder eine **Liste** (eine pro Kopie).

## Ausgänge

- **Geometrie** (beliebig) — die gestempelten Kopien als Liste, jede ihre eigene Gruppe.

## Der Index-Eingang — ein Mitglied oder eine Pro-Ort-Ziehung

**Index** (typisiert *beliebig*) wählt, welches Mitglied der verdrahteten **Sammlung** jeder Ort erhält:

- **Eine Zahl** — jeder Ort stempelt dieses eine Mitglied (0-basiert; läuft um, negative Werte zählen vom Ende).
- **Ein Zufall-„Pro Punkt"-Feld** — jeder Ort zieht unabhängig seinen eigenen Index, sodass jede Gitterzelle eine andere Variante erhält.
- **Jedes andere Wert-Feld** — pro Ort abgetastet, sodass ein räumliches Muster das Mitglied wählt.

**Drehung°** und **Skalieren** verhalten sich wie bei [Platzieren](node-place): eine Zahl wirkt einheitlich, ein Wert-Feld tastet dort ab, wo jede Kopie landet.

## Siehe auch

- [Platzieren](node-place) — die Einzelform-Version · [DrehenVariante](node-rotatevariant) · [SpiegelnVariante](node-mirrorvariant) · [DrehenSpiegelnVariante](node-rotatemirrorvariant) — dieselbe Idee mit Drehung und Spiegelung.
- [Sammeln](node-collect) — die Sammlung aufbauen · [Zufall](node-random) — ein anderes Mitglied pro Ort über **Index** · [Listen & Sammlungen](lists-collections)
