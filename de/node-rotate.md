<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › Drehen

‹ Vorherige: [Verschieben XY](node-translate-xy) | Nächste: [Skalieren](node-scale) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-rotate.png" width="60" alt="Drehen-Knotensymbol">&nbsp;&nbsp;&nbsp;Drehen (Knoten)</h1>

*n gedrehte Kopien der Geometrie um einen Zentrumspunkt; oder verdrahte ein Wert-Feld in Winkel, um jedes Element per Bild an Ort und Stelle zu drehen (ein Fluss-/Orientierungsfeld).*

<p align="center"><a href="../images/de/diagrams/node-rotate-effect.png"><img src="../images/de/diagrams/node-rotate-effect.png" width="420" alt="Eine L-Form bei 9 Uhr, im Uhrzeigersinn um ein Zentrum in 90-Grad-Schritten gedreht."></a></p>

<p align="center"><a href="../images/de/diagrams/node-rotate.png"><img src="../images/de/diagrams/node-rotate.png" width="334" alt="Drehen-Knotendiagramm"></a></p>

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Drehen


## Eingänge

- **Geometrie** (beliebig) — die zu drehende Form.
- **Zentrum** (Punkt) — der Drehpunkt, um den die Kopien drehen.
- **Winkel°** (beliebig) — Grad pro Schritt (positiv dreht im Uhrzeigersinn); eine Zahl für das Muster, ein Wert-Feld, um jedes Element an Ort und Stelle zu drehen, oder eine **Liste** (ein Winkel pro Element).
- **Wiederholen** (Zahl) — wie viele gedrehte Kopien erzeugt werden; Kopie k ist um k × Winkel° gedreht.
- **Original behalten** (An/Aus) — behält zusätzlich das Original neben den Kopien.

## Ausgänge

- **Geometrie** (beliebig) — die gedrehten Kopien als Liste, jede ihre eigene Gruppe.

## Der Winkel°-Eingang — Zahl oder Feld

**Winkel°** ist typisiert *beliebig*, und der ganze Knoten ändert damit sein Verhalten:

- **Eine Zahl** — das rotatorische Muster: **Wiederholen** Kopien der Geometrie, jede um ein weiteres Winkel° um den **Zentrum**-Punkt gedreht (**Original behalten** behält das Original neben ihnen).
- **Ein Wert-Feld** — jedes Element wird stattdessen **an Ort und Stelle** gedreht, um seinen eigenen Schwerpunkt, um den Wert des Feldes dort. **Wiederholen**, **Zentrum** und **Original behalten** werden ignoriert — das ist ein Fluss-/Orientierungsfeld aus einem Bild. (Ein rotationssymmetrisches Element wie ein Kreis zeigt keine Änderung.)

## Siehe auch

- **In der Modellierungsansicht:** [Drehen](transform-rotate) — wende dieselbe Drehung direkt auf der Zeichenfläche an.
- [DrehenVariante](node-rotatevariant) — dreht bei jedem Drehschlitz ein anderes Mitglied einer Sammlung in die Rotation statt einer festen Form.
- [Transformieren-Knoten](nodes-transform)
