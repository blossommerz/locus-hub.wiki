<!-- breadcrumb -->
[Home](Home) › Verschweißen & Nähte

‹ Zurück: [Aufräumen](cleanup) | Weiter: [Stilpaletten & Neu einfärben](style-palettes) ›

# Modellieren — Bearbeiten

<!-- /breadcrumb -->

# Verschweißen & Nähte

*Verschmilz gekachelte Kopien zu einer durchgehenden Form, indem du die Grenzkanten markierst, die sich auflösen sollen.*

<p align="center"><a href="../images/de/diagrams/weld-seams-stages.png"><img src="../images/de/diagrams/weld-seams-stages.png" width="680" alt="Drei Stufen: eine einzelne Basiskachel mit einem an jeder Kante geschnittenen Kreis und ihren als Nähte markierten Kanten; vier 2x2 angeordnete Kacheln, sodass sich die Kanten-Kreise zu vollen Kreisen treffen, mit den geteilten Grenzen als Nähte markiert; und ein großes verschweißtes Feld, in dem sich die inneren Nähte aufgelöst haben, sodass durchgehende vollständige Kreise mit intaktem Außenumfang übrig bleiben."></a></p>

Wenn du ein Motiv zu einem gekachelten oder angeordneten Feld replizierst, behält jede Kopie ihre eigenen Kanten — sodass dort, wo sich zwei Kopien berühren, eine doppelte Linie die Naht entlangläuft. **Verschweißen** löst diese gemeinsamen Grenzen auf und verschmilzt die Kopien zu einer durchgehenden Region. Der Trick ist, Verschweißen mitzuteilen, welche Kanten Kopiegrenzen sind (auflösen) und welche echte Musterlinien sind (behalten). Dafür sind **Nähte** da.

## Was eine Naht ist

Eine Naht ist eine gerade Kante, die du markierst, um zu sagen: *das ist eine Kachel- oder Kopiegrenze*. Sie explizit zu markieren — statt Locus danach raten zu lassen — ist es, was das Verschweißen bei dichten Mustern zuverlässig macht, wo Raten früher übermäßig auflöste und Löcher stanzte.

Einmal markiert, **übersteht eine Naht die ganze Pipeline**. Sie überträgt sich durch:

- Transformationen und Replikation — Drehen, Muster und Muster: Gerichtet behalten die Markierung,
- Booleans — das Schneiden eines Musters mit einer nahtmarkierten Umrandung markiert genau die von der Umrandung abgeleiteten Kanten und lässt die eigenen Kanten des Musters in Ruhe,
- Polarverzerrung — eine gerade radiale Domänenkante bleibt durch die Verzerrung eine Naht,
- das Realisieren von Knotengeometrie zurück ins Modell.

## Nähte markieren

Es gibt ein paar Wege zu markieren, je nachdem, wo deine Geometrie lebt.

- **Auf handgezeichneter Geometrie** — wähle ein gerades Segment (oder eine Region, um ihre geraden Grenzkanten zu markieren) und schalte den **Naht**-Schalter in der Stilpalette um. Du kannst auch **Als Naht markieren** oder **Naht entfernen** aus der Befehlspalette tippen.
- **Auf Knotengraph-Geometrie** — Geometrie, die aus Knoten realisiert wurde, kann nicht von Hand markiert werden, also markiere sie vorgelagert im Knotengraphen. **Außenkanten auswählen** zieht den Umfang eines gekachelten Feldes (jede Kante, die nur an eine Kachel grenzt), und der **Als Naht markieren**-Knoten stempelt diese Kanten als Nähte. Speise eines in das andere, und du hast den ganzen Umriss in einem Zug markiert.

Um deine Arbeit zu prüfen, schalte **Ansicht ▸ Nähte anzeigen** ein — jede nahtmarkierte Kante zeichnet sich in leuchtendem Neongrün nach, sowohl auf deinem Modell als auch in der Live-Vorschau des Knotengraphen.

## Wie Nähte das Verschweißen steuern

<p align="center"><a href="../images/de/diagrams/weld-seams-conditions.png"><img src="../images/de/diagrams/weld-seams-conditions.png" width="560" alt="Eine Regelkarte mit vier Randfällen: eine Naht, die eine andere Naht trifft (eine gemeinsame Kopiegrenze), löst sich auf; eine Naht ohne Partner, wie ein Außenumfang, übersteht; eine unmarkierte Musterlinie übersteht; und jeder Bogen oder jede Kurve, die nie eine Naht ist, übersteht."></a></p>

Die Regel ist absichtlich strikt: Verschweißen löst eine gerade Kante **nur auf, wenn sie eine Naht ist, die auf einer anderen Naht sitzt**. Alles andere übersteht — unmarkierte innere Musterlinien, Bögen und Kurven (die nie Nähte sind), und eine Naht ohne Partner, wie ein Außenumfang. Nur die Kopiegrenzen und ausschließlich die Kopiegrenzen zu markieren gibt dir also ein sauberes Verschmelzen mit intaktem Umfang und ohne Löcher.

> [!TIP]
> Die Einstellung **Verschweiß-Toleranz** ist ein kleiner Spielraum-Regler für geringe Float-Fehlausrichtung zwischen zwei Seiten einer Naht. Halte sie klein — sie ist kein „alles verschweißen"-Regler. Sie zu weit zu öffnen lässt unzusammenhängende Kanten kollidieren und bricht das Verschmelzen.

## Warum die Domäne quadratisch sein muss

<p align="center"><a href="../images/de/diagrams/weld-seams-polar.png"><img src="../images/de/diagrams/weld-seams-polar.png" width="560" alt="Zwei Polarverzerrungs-Ringe. Eine schiefe Domäne verzerrt sich zu einem Ring, der sich nicht schließt: eine radiale Naht klafft zu einer Lücke auf, die sich zum Außenradius hin verbreitert, sodass die Naht unverschweißt bleibt. Eine quadrierte, achsenausgerichtete Domäne verzerrt sich zu einem durchgehenden Ring mit aufgelösten Nähten."></a></p>

Damit sich zwei Kopien verschweißen, müssen ihre gemeinsamen Grenzen exakt übereinstimmen — das rechte Profil von Kopie eins muss zum linken Profil von Kopie zwei passen, Kante für Kante. Das passiert nur, wenn die Domäne, aus der du kachelst, **achsenausgerichtet ist und eine ganze Zahl von Gitterperioden umspannt**.

Eine auch nur leicht schief gezeichnete Domäne ist der übliche Grund, warum ein Verschweißen nichts tut: eine Neigung von ein paar Hundertsteln einer Einheit kann die beiden Grenzen am Außenradius ein Zehntel einer Einheit auseinanderlassen, und nichts, das so weit auseinander ist, verschmilzt. Die Lösung ist, die Domäne zu einem echten achsenausgerichteten Rechteck zu schieben, dimensioniert auf ein exaktes Vielfaches des Gittervektors. Mit quadrierter Domäne lösen sich die Kopie-Nähte bei der Standardtoleranz auf, und das Muster läuft durchgehend um den Ring.

> [!CAUTION]
> **Gegen den Build prüfen**
> Domänen-Quadrierung zählt am meisten für Polarverzerrung, wo sich Kopien um ein Zentrum wickeln und kleine Grenzfehlausrichtungen mit dem Radius wachsen. Wenn eine Verzerrungs-Verschweißung Nähte übrig lässt, prüfe das Domänen-Rechteck, bevor du die Verschweiß-Toleranz anfasst.
