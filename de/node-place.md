<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › Platzieren

‹ Vorherige: [Muster: Gerichtet](node-array-directed) | Nächste: [PlatzierenVariante](node-placevariant) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-place.png" width="60" alt="Platzieren-Knotensymbol">&nbsp;&nbsp;&nbsp;Platzieren (Knoten)</h1>

*Stempelt eine Kopie einer Geometrie auf jeden Punkt einer Liste; ihr Basispunkt landet auf jedem Punkt (Schwerpunkt, wenn nicht verdrahtet).*

<p align="center"><a href="../images/de/diagrams/node-place-effect.png"><img src="../images/de/diagrams/node-place-effect.png" width="540" alt="Platzieren-Effekt: eine L-förmige Geometrie, unverändert auf jeden Punkt eines 3×2-Rasters gestempelt, das Original in neutraler Tinte und die platzierten Kopien in Akzentfarbe, jede an ihrem Basispunkt landend."></a></p>

<p align="center"><a href="../images/de/diagrams/node-place.png"><img src="../images/de/diagrams/node-place.png" width="334" alt="Platzieren-Knotendiagramm"></a></p>

Drehung/Skalieren gelten um den Basispunkt und nehmen jeweils eine Zahl oder ein Wert-Feld (abgetastet, wo die Kopie landet)

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Platzieren


## Eingänge

- **Geometrie** (beliebig) — die auf jeden Punkt zu stempelnde Form.
- **Punkte** (Punkt) — die Zielorte; auf jedem landet eine Kopie.
- **Basispunkt** (Punkt) — die Stelle an der Quelle, die auf jedem Punkt landet; Standard ist der Schwerpunkt.
- **Drehung°** (beliebig) — Drehung um den Basispunkt vor dem Verschieben; eine Zahl, ein Wert-Feld, abgetastet, wo die Kopie landet, oder eine **Liste** (eine pro Kopie).
- **Skalieren** (beliebig) — Größenänderung um den Basispunkt vor dem Verschieben; eine Zahl, ein Wert-Feld, abgetastet, wo die Kopie landet, oder eine **Liste** (eine pro Kopie).

## Ausgänge

- **Geometrie** (beliebig) — die gestempelten Kopien als Liste, jede ihre eigene Gruppe.

## Drehung° und Skalieren — Zahl oder Feld

Sowohl **Drehung°** als auch **Skalieren** sind typisiert *beliebig* und wirken um den Basispunkt der Kopie, bevor sie auf ihr Ziel verschoben wird:

- **Eine Zahl** — dieselbe Drehung / Skalierung für jede Kopie.
- **Ein Wert-Feld** — abgetastet an jedem **Zielpunkt**, sodass jede Kopie dort, wo sie landet, vom Bild gedreht oder skaliert wird.

## Siehe auch

- [PlatzierenVariante](node-placevariant) — stempelt bei jedem Ort ein anderes Mitglied einer Sammlung statt einer festen Form.
- [Transformieren-Knoten](nodes-transform)
