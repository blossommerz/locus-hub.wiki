<!-- breadcrumb -->
[Home](Home) › Die Symmetrienotation lesen

‹ Zurück: [Hexagonales Gitter](hexagonal-lattice) | Weiter: [Das Random-Tiler-System](random-tiler) ›

# Muster & Symmetrie

<!-- /breadcrumb -->

# Die Symmetrienotation lesen

Jede der [17 Tapetengruppen](wallpaper-groups) trägt einen kurzen Code — `p1`, `cmm`, `p4m`, `p6m` — und diese Codes sind nicht willkürlich. Sie sind **internationale (Hermann-Mauguin-)Notation**, die Standard-Kurzschrift, die Kristallografen für die zweidimensionalen Symmetriegruppen benutzen, und sie sind dieselben Bezeichnungen, die Locus auf seine Cluster-Voreinstellungen und auf die Notationshälfte jedes Gruppendiagramms setzt. Sobald du den Code lesen kannst, sagt dir der Name allein, welche Spiegel, Gleitungen und Drehungen ein Muster hat.

## Was das Symbol kodiert

Ein Tapetengruppen-Symbol liest sich von links nach rechts als kurzes Rezept:

1. **Gitterbuchstabe — `p` oder `c`.** `p` ist eine *primitive* Zelle: das sich wiederholende Parallelogramm trägt Gitterpunkte nur an seinen Ecken. `c` ist eine *zentrierte* Zelle: ein zusätzlicher Gitterpunkt sitzt in der Mitte, benutzt, wenn ein rhombisches Muster sauberer auf einem Rechteck zu beschreiben ist. Nur zwei der siebzehn sind zentriert — `cm` und `cmm`.
2. **Drehordnung — `1`, `2`, `3`, `4` oder `6`.** Die höchste Ordnung von Drehsymmetrie im Muster. `1` bedeutet keine (nur Translationen); `2` ist eine Halbdrehung, `4` eine Vierteldrehung, und so weiter. Die *kristallografische Beschränkung* ist der Grund, warum 5-fache und 7-fache nie vorkommen — keine solche Drehung kann die Ebene periodisch kacheln.
3. **Richtungssymbole — `m`, `g` oder `1`.** Jede verbleibende Position beschreibt, was entlang einer bestimmten Gitterrichtung passiert: `m` eine **Spiegel**achse (Reflexion), `g` eine **Gleit**achse (Reflexion-und-Verschiebung), `1` nichts in dieser Richtung.

Das Symbol nennt also der Reihe nach den Zelltyp, die stärkste Drehung, und dann die Reflexionen und Gleitungen Richtung für Richtung.

## Ein Symbol Position für Position lesen

- **`p4m`** — primitive Zelle, 4-fache Drehung, Spiegellinien. Die volle Form `p4mm` schreibt aus, dass die Spiegel in *zwei* verschiedenen Richtungen verlaufen: durch die 4-fach-Zentren und diagonal zwischen ihnen.
- **`pmg`** — primitiv, 2-fach, mit einem **M**irror (Spiegel) in einer Richtung und einer **G**leitung in der senkrechten. Volle Form `p2mg`.
- **`pgg`** — primitiv, 2-fach, **G**leitungen in beide Richtungen und überhaupt keine Spiegel. Volle Form `p2gg`.
- **`p3m1` vs. `p31m`** — beide sind primitiv mit 3-facher Drehung und Spiegeln, aber die *Position* des `m` und der `1` verzeichnet, wo diese Spiegel relativ zum Gitter sitzen. In `p3m1` liegt jedes 3-fach-Zentrum **auf** einer Spiegellinie; in `p31m` verlaufen die Spiegel entlang der Zellkanten, und manche 3-fach-Zentren sitzen **abseits** davon. Gleiche Zutaten, unterschiedliche Anordnung — und die Notation ist der einzige Teil des Namens, der sie unterscheidet.

Genau dieses letzte Paar zeigt, warum die *Positionen* der Richtung wichtig sind: `m1` und `1m` sind nicht dieselbe Gruppe.

## Kurzform vs. Vollform

Die Codes auf der Seite der Tapetengruppen sind die **kurze** Form — die alltäglichen Namen. Jede hat auch eine **volle** Form, die jede Position explizit ausschreibt:

| Kurz | Voll | Kurz | Voll |
|---|---|---|---|
| `p1` | `p1` | `cmm` | `c2mm` |
| `p2` | `p211` | `p4` | `p4` |
| `pm` | `p1m1` | `p4m` | `p4mm` |
| `pg` | `p1g1` | `p4g` | `p4gm` |
| `cm` | `c1m1` | `p3` | `p3` |
| `pmm` | `p2mm` | `p3m1` | `p3m1` |
| `pmg` | `p2mg` | `p31m` | `p31m` |
| `pgg` | `p2gg` | `p6` | `p6` |
| | | `p6m` | `p6mm` |

Die Kurzform lässt einfach `1`en und `m`en weg, die abgeleitet werden können, solange keine Mehrdeutigkeit bleibt — `p1m1` fällt zu `pm` zusammen, `p2mm` zu `pmm`. `p3m1` und `p31m` behalten ihre `1`en genau deshalb, weil das ist, was sie unterscheidet.

## Die Meistertafel

Die maßgebliche Ein-Seiten-Referenz ist **Chart 2** aus Doris Schattschneiders Aufsatz von 1978, *The Plane Symmetry Groups: Their Recognition and Notation*. Sie zeichnet alle 17 Gitterzellen mit ihren Symmetrieelementen und gibt sowohl die kurze als auch die volle internationale Notation für jede an — die Quelle, der die Locus-Notationsdiagramme folgen.

<a href="https://raw.githubusercontent.com/wiki/blossommerz/locus-hub/files/schattschneider-1978-plane-symmetry-groups.pdf"><img src="../images/symmetry-notation/schattschneider-chart2-p442.png" width="100%" alt="Schattschneider Chart 2 — die 17 ebenen Symmetriegruppen, jede gezeichnet als Gitterzelle mit ihren Spiegelachsen (Doppellinien), Gleitachsen (gestrichelt), Drehzentren (Raute 2-fach, Dreieck 3-fach, Quadrat 4-fach, Sechseck 6-fach), und internationaler Notation in Kurzform mit der vollen Notation in Klammern"></a>

*Chart 2 aus Schattschneider (1978), S. 442. **Klicke auf die Tafel, um den vollständigen Aufsatz (PDF) herunterzuladen.** Zu Referenzzwecken wiedergegeben.*

Die Tafel lesen: Doppellinien sind Spiegel(reflexions)achsen, gestrichelte Linien sind Gleitachsen, und die kleinen offenen Formen markieren Drehzentren — Raute = 2-fach, Dreieck = 3-fach, Quadrat = 4-fach, Sechseck = 6-fach. Der gepunktete Umriss bei `cm` und `cmm` markiert die „zentrierte Zelle". Das sind dieselben Konventionen, die Locus im **Guides**-Ausgang jeder Gruppe zeichnet.

## Warum dieser Aufsatz

Vor Schattschneider lebte die internationale (Hermann-Mauguin-)Notation vor allem in der kristallografischen Literatur, wo sie aufgewachsen war, um dreidimensionale Kristalle zu beschreiben, und unhandlich anzuwenden war auf flache, zweidimensionale Muster. Ihr Aufsatz tat zwei Dinge, die ihn zu einer Standardreferenz machten — er taucht immer noch in den Bibliografien des Fachs auf, von *The American Mathematical Monthly* bis MathWorld:

- Er **legte die vollen und kurzen internationalen Symbole für alle 17 Gruppen nebeneinander** in einer klaren Tafel dar, versöhnte die konkurrierenden damals gebräuchlichen Notationen und einigte sich auf die Namen, die Mathematiker, Kachelungstheoretiker und Designer seither benutzen — genau die Codes auf der Seite der Tapetengruppen.
- Er gab ein **praktisches Erkennungsverfahren**: einen Schritt-für-Schritt-Weg, um zu identifizieren, zu welcher der 17 Gruppen ein gegebenes periodisches Muster gehört, indem gefragt wird, was seine höchste Drehung ist, ob es Reflexionen hat und ob es Gleitungen hat. Der in unzähligen späteren Texten (und heute auf Wikipedia) reproduzierte Entscheidungstabellen-Ansatz stammt daher.

Diese Kombination — eine Notation, die du *lesen* kannst, und eine Methode, der du *folgen* kannst — ist der Grund, warum der Aufsatz zählt, wenn du Tapetensymmetrie analysierst: Er verwandelt „welche der siebzehn ist das?" von einer Expertenermessensfrage in etwas, das jeder herausfinden und eindeutig benennen kann.

> **Zitat.** Doris Schattschneider, „The Plane Symmetry Groups: Their Recognition and Notation," *The American Mathematical Monthly* **85**, Nr. 6 (Juni–Juli 1978): 439–450.

## Wie es sich auf das abbildet, was du in Locus siehst

Der **Guides**-Ausgang jeder Gruppe — die Notationsansicht auf der Seite der [Tapetengruppen](wallpaper-groups) — zeichnet genau diese Elemente: Spiegellinien als Doppellinien, Gleitlinien gestrichelt, und Drehzentren als die Sechseck-/Quadrat-/Dreieck-/Raute-Glyphen. Der Code, die Tafel und die Hilfslinien auf der Leinwand beschreiben alle dieselbe Symmetrie auf drei Arten.

## Verwandte Themen

- [Die 17 Tapetengruppen](wallpaper-groups) — jede Gruppe als Cluster-Voreinstellung, mit ihrer Kachelung, ihrem Cluster-Knoten und Notationsdiagramm.
