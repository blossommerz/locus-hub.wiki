<!-- breadcrumb -->
[Home](Home) › Phyllotaxis — eine Sonnenblumen-Streuung

‹ Zurück: [Das Random-Tiler-System](random-tiler) | Weiter: [Die Halbton-Pipeline](pipeline) ›

# Muster & Symmetrie

<!-- /breadcrumb -->

# Phyllotaxis — eine Sonnenblumen-Streuung

*Ein kurzes praktisches Rezept — platziere Hunderte von Punkten auf einer Spirale, die vollständig vom Knotengraphen gesteuert wird.*

<p align="center"><a href="../images/de/diagrams/const-golden-angle.png"><img src="../images/de/diagrams/const-golden-angle.png" width="100%" alt="Eine Phyllotaxis-Sonnenblumen-Streuung: Punkte werden bei aufeinanderfolgenden 137,5°-Drehungen platziert, wobei der Radius mit der Quadratwurzel des Index wächst"></a></p>

<p align="center"><a href="../images/de/diagrams/phyllotaxis-graph.png"><img src="../images/de/diagrams/phyllotaxis-graph.png" width="100%" alt="Der Phyllotaxis-Knotengraph: Reihe speist zwei Zweige — eine Multiplikation mit goldenAngle ergibt die Winkel; eine Potenz von 0,5 und anschließende Multiplikation mit spacing ergibt die Radien — beide fließen in Punkt: Polar, dessen Punkte Platzieren speisen, das an jedem ein Motiv stempelt."></a></p>

Das ist die Spirale, die ein Sonnenblumenkopf bildet — Hunderte von Blüten, so gleichmäßig gepackt, dass nirgendwo im Blütenboden Lücken oder Nähte entstehen. Du platzierst sie nicht von Hand. Du beschreibst die Regel einmal im Knotengraphen und lässt das ganze Feld daraus entstehen.

## Die Regel hinter der Spirale

Nummeriere die Punkte `0, 1, 2, 3, …` und platziere Punkt `i` mit zwei Werten, die aus seinem Index berechnet werden:

- **Winkel** — `i × goldenAngle`, wobei `goldenAngle` **137,50776°** ist. Jeder Punkt sitzt eine goldene Drehung weiter als der vorherige. Dieser Winkel ist der Grund, warum sich die Blüten nie zu Speichen ausrichten: Keine ganze Anzahl von Umdrehungen wiederholt sich je, sodass jeder neue Punkt in der breitesten verbleibenden Lücke landet.
- **Radius** — `spacing × √i`. Die Quadratwurzel ist es, die den Blütenboden **gleichmäßig** packt. Die Fläche wächst mit dem Quadrat des Radius, sodass eine Schrittweite des Radius um √i jedem aufeinanderfolgenden Punkt dieselbe Flächenscheibe gibt — die Blüten bleiben von der Mitte bis zum Rand gleich groß.

`goldenAngle` ist eine benannte Palettenkonstante: Du tippst nicht die Ziffern, sondern ihren Namen und legst sie als Zahl ab. Die vollständige Palette findest du unter [Konstanten & Einheitenumrechnungen](constants).

## Aufbau im Knotengraphen

Alles Folgende geschieht im Knotenfenster. Der [Rechnen](node-math)-Knoten ist **listenbewusst** — gib ihm eine ganze Liste, und er wendet seine Operation auf jedes Element an — sodass du die gesamte Streuung ohne eine einzige Schleife aufbaust.

1. **[Reihe](node-series)** — setze **Anzahl 400, Start 0, Schritt 1**. Das ist die Indexliste `i`: die Zahlen `0, 1, 2, … 399` auf einem dicken Kabel.
2. **[Rechnen](node-math)** auf **×** gestellt, mit **A = i** und **B = goldenAngle**. Jeder Index wird mit dem goldenen Winkel multipliziert, was die **Winkel**-Liste ergibt.
3. Baue die Radien in zwei Schritten:
   - **[Rechnen](node-math)** auf **^ (Potenz)** gestellt, mit **A = i** und **B = 0,5** — das ist √i für jeden Index.
   - **[Rechnen](node-math)** auf **×** gestellt, mit **B = spacing** (beginne bei etwa **8**). Das skaliert √i zur **Radien**-Liste. Da Rechnen über die Liste abbildet, laufen beide Operationen gleichzeitig über alle 400 Indizes.
4. **[Punkt: Polar](node-point-polar)** — verdrahte **Winkel = Winkel**, **Radius = Radien**, und lass **Zentrum** im Ursprung. Er liest die beiden Listen index-für-index und gibt die **Punkteliste** zurück — die Spirale selbst.
5. **[Platzieren](node-place)** ein kleines Motiv auf diese Punkte, um an jedem eine Blüte wachsen zu lassen — oder verdrahte die **Radien**-Liste in einen **[Kreis: Zentrum + Radius](node-circle-center-radius)** (sein Radius-Eingang ist listenbewusst), sodass jeder Kreis nach außen zum Rand hin wächst.
6. **Realisieren**, um die Geister in echte Geometrie zu backen, die du auswählen und darauf aufbauen kannst.

## Damit spielen

Ändere einen Eingang, und das ganze Feld reagiert live:

- **Anzahl** legt fest, wie voll der Blütenboden ist — schiebe [Reihe](node-series) auf 800 für einen dichteren Kopf, auf 100 herunter für einen spärlichen.
- **spacing** legt fest, wie eng die Blüten gepackt sind — ein kleinerer Wert zieht die ganze Spirale nach innen.
- **goldenAngle** ist die magische Zahl. Verschiebe ihn auch nur um einen Bruchteil eines Grades von 137,50776° weg, und die gleichmäßige Packung bricht in sichtbare gekrümmte Arme zusammen — eine gute Möglichkeit, genau zu sehen, wie viel der goldene Winkel bewirkt.

## Verwandte Themen

- [Reihe](node-series) — die Indexliste, die die ganze Streuung antreibt.
- [Punkt: Polar](node-point-polar) — verwandelt Winkel-Radius-Paare in Punkte.
- [Rechnen](node-math) — listenbewusste Arithmetik für Winkel und Radien.
- [Konstanten & Einheitenumrechnungen](constants) — wo `goldenAngle` und der Rest der Palette leben.
- [Listen & Sammlungen](lists-collections) — wie das dicke Kabel eine ganze Liste durch einen Knoten trägt.
