<!-- breadcrumb -->
[Start](Home) › [Primitive](nodes-primitives) › Rechteckraster

‹ Zurück: [Polygon](node-polygon) | Weiter: [Dreiecksraster](node-triangular-grid) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-grid.png" width="60" alt="Rechteckraster – Knotensymbol">&nbsp;&nbsp;&nbsp;Rechteckraster (Knoten)</h1>

*Ein parametrisches rechteckiges Punktegitter.*

<p align="center"><a href="../images/de/diagrams/node-grid-effect.png"><img src="../images/de/diagrams/node-grid-effect.png" width="500" alt="Der Rechteckraster-Knoten erzeugt ein Gitter aus Punkten mit Anzahl X mal Anzahl Y, im Abstand X horizontal und Abstand Y vertikal verteilt. Der Ausgang Segmente zeichnet die Zeilen- und Spaltenlinien durch das Gitter."></a></p>

<p align="center"><a href="../images/de/diagrams/node-grid.png"><img src="../images/de/diagrams/node-grid.png" width="360" alt="Rechteckraster – Knotendiagramm"></a></p>

**Kategorie:** [Primitive](nodes-primitives) · **Hinzufügen-Menü:** Primitive ▸ Rechteckraster

Vier Zahlen — zwei Anzahlen und zwei Abstände — definieren ein rechteckiges Gitter. Jede ist ein Eingangs-**Port**: er zeigt einen editierbaren Wert, wenn nichts verdrahtet ist, oder kann von einem [Schieberegler](node-slider) angesteuert werden, sodass sich das Raster live in der Größe ändert. Der Knoten hat **zwei Ausgänge**: **Punkte**, das bloße Gitter (speise es als Zentren in einen [Kreis: Zentrum + Radius](node-circle-center-radius), als Ecken eines Rechtecks, oder weiter zu Realisieren), und **Segmente**, dasselbe Gitter mit seinen Zeilen- und Spaltenlinien gezeichnet.

## Eingänge

- **Anzahl X** (Zahl) — wie viele Spalten.
- **Anzahl Y** (Zahl) — wie viele Zeilen.
- **Abstand X** (Zahl) — horizontaler Abstand zwischen Punkten, in **mm**.
- **Abstand Y** (Zahl) — vertikaler Abstand zwischen Punkten, in **mm**.

## Ausgänge

- **Punkte** (Punkt) — das bloße Punktegitter.
- **Segmente** (Kurve) — die Zeilen- und Spaltenlinien durch das Gitter.
