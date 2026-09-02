<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › Verschieben XY

‹ Vorherige: [Verschieben](node-move) | Nächste: [Drehen](node-rotate) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-translate-xy.png" width="60" alt="Verschieben XY-Knotensymbol">&nbsp;&nbsp;&nbsp;Verschieben XY (Knoten)</h1>

*Geometrie kopieren, gestuft um einen eingegebenen X/Y-Versatz (n Kopien), jede eine eigene Gruppe; das numerische Gegenstück zu Verschieben.*

<p align="center"><a href="../images/de/diagrams/node-translate-xy-effect.png"><img src="../images/de/diagrams/node-translate-xy-effect.png" width="520" alt="Verschieben-XY-Effekt: eine L-Form, gestuft durch einen numerischen X- dann Y-Versatz in wiederholte Kopien, der Versatz gezeigt als Rechtwinkelmaß von der unteren rechten Ecke aus."></a></p>

<p align="center"><a href="../images/de/diagrams/node-translate-xy.png"><img src="../images/de/diagrams/node-translate-xy.png" width="334" alt="Verschieben XY-Knotendiagramm"></a></p>

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Verschieben XY


## Eingänge

- **Geometrie** (beliebig) — die zu kopierende(n) Form(en).
- **X** (Zahl) — der horizontale Versatz zwischen aufeinanderfolgenden Kopien, in **mm**.
- **Y** (Zahl) — der vertikale Versatz zwischen aufeinanderfolgenden Kopien, in **mm**.
- **Anzahl** (Zahl) — wie viele Kopien erzeugt werden; Kopie k landet bei k × (X, Y).
- **Original behalten** (ein/aus) — behält auch das Original an seinem Platz neben den Kopien.

## Ausgänge

- **Geometrie** (beliebig) — die Kopien als Liste, jede eine eigene Gruppe.
