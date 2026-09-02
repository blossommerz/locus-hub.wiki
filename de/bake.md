<!-- breadcrumb -->
[Home](Home) › Backen

‹ Zurück: [Referenz](reference) | Weiter: [In Knoten umwandeln](convert-to-nodes) ›

# Brücke zwischen Modellieren & Knoten

<!-- /breadcrumb -->

# Backen — die Geometrie befreien

*Verwandle ein knotenerzeugtes Objekt in freie, bearbeitbare Konstruktionsgeometrie.*

<p align="center"><a href="../images/de/diagrams/bake-vs-detach.png"><img src="../images/de/diagrams/bake-vs-detach.png" width="100%" alt="Zwei Loslöse-Operationen im Vergleich. Oben: von einem Knotengraph-Chip führt eine Verbindung zu einem Objekt; eine mit Backen beschriftete Schere schneidet sie (die Verbindung wird hinter dem Schnitt gestrichelt), das Objekt wird als freie (gebackene) Konstruktion befreit — abgeschnitten vom Knotengraphen. Unten: von einem Konstruktions-Chip wird dieselbe Verbindung von einer mit Ablösen beschrifteten Schere durchtrennt, das Objekt wird befreit — abgeschnitten von der Konstruktion."></a></p>

**Backen** nimmt ein Objekt, das der Knotengraph erzeugt hat (via [Realisieren](realize)), und verwandelt
es in **freie, bearbeitbare Konstruktionsgeometrie** — losgelöst vom Knotengraphen, der es geschaffen
hat. Es ist die Antwort auf „Diese Knotenausgabe gefällt mir; jetzt lass mich sie von Hand bearbeiten.“

## Wie es funktioniert

Wähle ein realisiertes (verwaltetes) Objekt im Modell aus und führe **Backen** aus (Bearbeiten-Menü, Palette
oder die Modell-Werkzeugleiste, neben Ablösen). Was du auswählst, bestimmt, wie viel gebacken wird: wähle die
**gesamte Gruppe** eines Knotens, um den ganzen Knoten zu backen, oder wähle **einzelne Objekte**, um
nur diese zu backen — ein *selektives Backen*, das den Rest des Knotens live lässt. Locus:

- **klont** die Geometrie des Knotens in neue freie Objekte,
- steckt die definierenden Punkte in eine verschachtelte **„Gerüst“**-Untergruppe, sodass nichts lose
  bleibt (das Ziehen der äußeren Gruppe trägt die ganze Anordnung mit),
- verpackt sie in eine Gruppe namens **„&lt;Ausgabe&gt; (gebacken)“** und
- **blendet** die ursprüngliche Knotenausgabe **aus** (sie erscheint wieder, wenn du die Eingänge des Knotengraphen änderst).

Das Backen ist vollständig rückgängig machbar.

## Backen vs. Ablösen

Das sind zwei verschiedene „Loslöse“-Operationen, und der Unterschied ist wichtig:

- **[Ablösen](duplicate-detach)** trennt ein Objekt von seiner **Konstruktions**-
  Abstammung. Es ist reines Konstruktionswerkzeug — es überspringt bewusst knoteneigene (verwaltete)
  Objekte.
- **Backen** trennt ein knoten-**erzeugtes** Objekt vom **Knotengraphen**.

Die Faustregel: **Ablösen schneidet von der Konstruktion; Backen schneidet vom Knotengraphen.**
