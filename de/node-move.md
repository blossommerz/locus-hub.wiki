<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › Verschieben

‹ Vorherige: [Transformieren](nodes-transform) | Nächste: [Verschieben XY](node-translate-xy) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-move.png" width="60" alt="Verschieben-Knotensymbol">&nbsp;&nbsp;&nbsp;Verschieben (Knoten)</h1>

*Kopiert Geometrie in Schritten entlang eines Von→Bis-Vektors (n Kopien); das Geometrie-Vektor-Gegenstück zu Verschieben XY.*

<p align="center"><a href="../images/de/diagrams/node-move-effect.png"><img src="../images/de/diagrams/node-move-effect.png" width="520" alt="Verschieben-Effekt: eine L-Form, in Schritten entlang eines Von-zu-Bis-Vektors zu wiederholten Kopien versetzt, das Original in neutraler Tinte und die verschobenen Kopien in Akzentfarbe."></a></p>

<p align="center"><a href="../images/de/diagrams/node-move.png"><img src="../images/de/diagrams/node-move.png" width="334" alt="Verschieben-Knotendiagramm"></a></p>

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Verschieben


## Eingänge

- **Geometrie** (beliebig) — die zu kopierende Form.
- **Von** (Punkt) — der Anfang des Schrittvektors.
- **Bis** (Punkt) — das Ende des Schrittvektors; der Schritt ist Bis − Von.
- **Anzahl** (Zahl) — wie viele Kopien erzeugt werden; Kopie k ist um k × den Schritt versetzt.
- **Original behalten** (An/Aus) — behält zusätzlich das Original neben den Kopien.

## Ausgänge

- **Geometrie** (beliebig) — die Kopien als Liste, jede ihre eigene Gruppe.

## Siehe auch

- **In der Modellierungsansicht:** [Verschieben](transform-move) — wende dieselbe Verschiebung direkt auf der Zeichenfläche an.
