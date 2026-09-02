<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › Skalieren

‹ Vorherige: [Drehen](node-rotate) | Nächste: [Spiegeln](node-mirror) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-scale.png" width="60" alt="Skalieren-Knotensymbol">&nbsp;&nbsp;&nbsp;Skalieren (Knoten)</h1>

*Geometrie um einen gleichmäßigen Faktor um ein Zentrum ändern (ihren eigenen Schwerpunkt, wenn kein Zentrum verdrahtet ist); verdrahte ein Wert-Feld in Skalieren für bildgesteuerte Halbtöne pro Element.*

<p align="center"><a href="../images/de/diagrams/node-scale-effect.png"><img src="../images/de/diagrams/node-scale-effect.png" width="500" alt="Skalieren-Effekt: eine L-Form, vergrößert von einem Zentrumspunkt aus, mit Projektionsstrahlen vom Zentrum durch ihre Ecken hin zur skalierten Kopie."></a></p>

<p align="center"><a href="../images/de/diagrams/node-scale.png"><img src="../images/de/diagrams/node-scale.png" width="334" alt="Skalieren-Knotendiagramm"></a></p>

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Skalieren


## Eingänge

- **Geometrie** (beliebig) — die zu verändernde Form.
- **Zentrum** (Punkt) — der Drehpunkt, um den skaliert wird; Standard ist der eigene Schwerpunkt der Geometrie.
- **Skalieren** (beliebig) — der Faktor; eine Zahl für die ganze Geometrie, ein Wert-Feld, um jedes Element an Ort und Stelle zu bemessen, oder eine **Liste** (ein Faktor pro Element).

## Ausgänge

- **Geometrie** (beliebig) — die skalierte Geometrie.

## Der Skalieren-Eingang — Zahl vs. Feld

- **Eine Zahl** — die gesamte Geometrie wird um diesen Faktor um den **Zentrum**-Punkt skaliert, oder um ihren eigenen Schwerpunkt, wenn Zentrum nicht verdrahtet ist.
- **Ein Wert-Feld** — jedes Element wird **an Ort und Stelle** um seinen eigenen Schwerpunkt skaliert, entsprechend dem Wert des Feldes dort (Zentrum wird ignoriert). Dies ist der klassische bildgesteuerte Halbton: Formen wachsen und schrumpfen nach Tonwert.

## Verwandt

- **Im Modellierfenster:** [Skalieren](transform-scale) — wende dieselbe Skalierung direkt auf der Zeichenfläche an.
