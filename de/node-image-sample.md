<!-- breadcrumb -->
[Start](Home) › [Bild & Felder](nodes-image-fields) › Bildabtastung

‹ Zurück: [Bild](node-image) | Weiter: [Kurven-Mapper](node-graph-mapper) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-image-sample.png" width="60" alt="Bildabtastung – Knotensymbol">&nbsp;&nbsp;&nbsp;Bildabtastung (Knoten)</h1>

*Verwandelt ein Bild in ein FELD von Werten (Helligkeit/R/G/B/Alpha), um andere Knoten anzusteuern; klicke die Pillen, um Kanal und Umbruch (Kacheln/Spiegeln/Strecken) einzustellen.*

<p align="center"><a href="../images/de/diagrams/node-image-sample-effect.png"><img src="../images/de/diagrams/node-image-sample-effect.png" width="500" alt="Ein Verlaufsbild links, rechts in ein Feld von Punkten verwandelt, jeder in Größe passend zur abgetasteten Helligkeit."></a></p>

<p align="center"><a href="../images/de/diagrams/node-image-sample.png"><img src="../images/de/diagrams/node-image-sample.png" width="334" alt="Bildabtastung – Knotendiagramm"></a></p>

**Kategorie:** [Bild & Felder](nodes-image-fields) · **Hinzufügen-Menü:** Bild & Felder ▸ Bildabtastung


## Eingänge

- **Bild** (beliebig) — das räumlich abzutastende Bild.
- **Kanal** (Aufklappmenü) — welcher Kanal gelesen wird: **Helligkeit** (Vorgabe), **Rot**, **Grün**, **Blau** oder **Alpha**. Als Aufklappmenü gezeigt, wenn unverdrahtet; verdrahte eine Ganzzahl 0–4, um ihn anzusteuern.
- **Umbruch** (Aufklappmenü) — wie das Feld außerhalb der Bildränder liest: **Strecken** (Rand festhalten, Vorgabe), **Kacheln** (wiederholen) oder **Spiegeln**.

## Ausgänge

- **Feld** (beliebig) — der abgetastete Kanal als Positions-zu-Wert-Feld.

## Siehe auch

- [Bild](node-image) — das Bild platzieren, das dieser Knoten abtastet · [Kurven-Mapper](node-graph-mapper) — das Feld durch eine Kurve umbilden · [Zufall](node-random) — ein Wert-Feld aus einer Zufallsziehung statt aus einem Bild.
- [Feldfähige Knoten](field-nodes) — welche Eingänge ein Feld lesen können · [Die Halbton-Pipeline](pipeline)
