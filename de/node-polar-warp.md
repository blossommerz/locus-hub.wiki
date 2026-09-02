<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › Polarverzerrung

‹ Vorherige: [DrehenSpiegelnVariante](node-rotatemirrorvariant) | Nächste: [Bild & Felder](nodes-image-fields) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-polar-warp.png" width="60" alt="Polarverzerrung-Knotensymbol">&nbsp;&nbsp;&nbsp;Polarverzerrung (Knoten)</h1>

*Wickelt den Begrenzungsrahmen-Bereich einer Geometrie auf einen Kreisring (Innen-/Außenradius); ihr X wird zum Winkel (Kanten treffen sich auf +Y), ihr Y wird zum Radius.*

<p align="center"><a href="../images/de/diagrams/node-polar-warp-effect.png"><img src="../images/de/diagrams/node-polar-warp-effect.png" width="500" alt="Polarverzerrung-Effekt: ein flaches Raster aus L-Formen, gebogen zu einem Ring um ein Zentrum, zwischen Innen- und Außenradius, die L-Formen fächern und krümmen sich beim Verziehen."></a></p>

<p align="center"><a href="../images/de/diagrams/node-polar-warp.png"><img src="../images/de/diagrams/node-polar-warp.png" width="334" alt="Polarverzerrung-Knotendiagramm"></a></p>

Endpunkte bewegen sich, Linien bleiben gerade. Potenz mildert die radiale Abstufung; verdrahte einen Kurven-Mapper in Radial, um sie von Hand zu formen

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Polarverzerrung


## Eingänge

- **Geometrie** (beliebig) — die Form, deren Begrenzungsrahmen der flache Bereich zum Verziehen ist.
- **Zentrum** (Punkt) — das Zentrum, um das der Kreisring gebaut wird.
- **Innenradius** (Zahl) — der Radius an der unteren Kante des Bereichs, in **mm**.
- **Außenradius** (Zahl) — der Radius an der oberen Kante des Bereichs, in **mm**.
- **Potenz** (Zahl) — mildert die radiale Abstufung der Zeilen.
- **Startwinkel°** (Zahl) — der Winkel, an dem die Naht fixiert ist.
- **Umdrehungen** (Zahl) — die Winkelspanne einer Kopie, in Umdrehungen.
- **Wiederholen** (Zahl) — wie viele Kopien um den Ring gewickelt werden.
- **Im Uhrzeigersinn** (An/Aus) — läuft im Uhrzeigersinn, wenn an.
- **Nähte verschweißen** (An/Aus) — löst geteilte Kanten zwischen Kopien auf.
- **Verschweiß-Toleranz** (Zahl) — die Abstandstoleranz zum Verschweißen von Nähten.
- **Radial** (beliebig) — ein Kurven-Mapper-Feld, das die radiale Abstufung formt.

## Ausgänge

- **Geometrie** (beliebig) — die verzerrte Geometrie auf dem Kreisring.

## Siehe auch

- [Kurven-Mapper](node-graph-mapper) — die Kurve, die der **Radial**-Eingang liest, um die Verzerrung zu formen.
- [Feldfähige Knoten](field-nodes) — welche Eingänge ein Feld lesen können
