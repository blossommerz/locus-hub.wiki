<!-- breadcrumb -->
[Home](Home) › Sockel & Kabel

‹ Zurück: [Wie der Knotengraph funktioniert](overview) | Weiter: [Knoten hinzufügen & verbinden](adding-nodes) ›

# Das Knotenfenster

<!-- /breadcrumb -->

# Sockel & Kabel

*Wie der Knotengraph Datentypen kodiert — die Sockelfarben und -formen, und was die Farbe und Dicke eines Kabels dir sagen.*

Jede Verbindung im Knotengraphen trägt **typisierte** Daten, und Locus kodiert diesen Typ darin, wie der Sockel und sein Kabel *aussehen*. Sobald du die Farben und Formen lesen kannst, kannst du verfolgen, was ein Kabel trägt, ohne irgendetwas anzuklicken.

## Sockeltypen — Farbe und Form

<p align="center"><a href="../images/de/diagrams/socket-types-legend.png"><img src="../images/de/diagrams/socket-types-legend.png" width="640" alt="Die zehn Sockeltypen, jeder mit seiner Form und Farbe gezeigt"></a></p>

Jeder Datentyp hat seine eigene **Farbe** und seine eigene **Form**, sodass du Typen auch auf einen Blick unterscheiden kannst (und selbst wenn Farbe schwer zu unterscheiden ist). Ein **Kabel wird in der Farbe des Typs gezeichnet, den es trägt**, sodass beide Enden und die Linie dazwischen übereinstimmen.

| Typ | Farbe | Form | Was er trägt |
|---|---|---|---|
| **Zahl** | `#cc5de8` traube | offener Ring | ein einfacher Wert |
| **Punkt** | `#4dabf7` blau | gefüllter Kreis | eine Position |
| **Kurve** | `#40c057` grün | Dreieck | eine Linie oder Kontur |
| **Region** | `#ff922b` orange | gefülltes Quadrat | eine gefüllte Fläche |
| **Boolean** | `#f06595` pink | rechtsweisendes Dreieck | ein Ein/Aus-Kennzeichen |
| **Farbe** | `#fcc419` gelb | gefülltes Sechseck | eine RGBA-Farbe |
| **Bild** | `#22b8cf` cyan | Umrissquadrat | ein Rasterbild |
| **String** | `#aeb6bf` schiefergrau | Fünfeck | Text |
| **Trigger** | `#845ef7` violett | hohle Raute | ein Impuls (Ausführung), der einen manuellen Knoten ausführt |
| **Any** | `#7c8a86` neutralgrau | gefüllter Kreis (wie Punkt) | ein flexibler Sockel, der annimmt, was immer du ihm gibst |

## Kabelfarbe folgt dem Wert

Weil ein Kabel seine Farbe vom Typ übernimmt, den es trägt, verrät dir die Farbkodierung den *Fluss* auf einen Blick. Der **Any**-Sockel ist der interessante Fall: Er **übernimmt den Typ von allem, was durch ihn hindurchgeht**. Verdrahte eine Region in einen `any`-Sockel, und dieser Sockel und sein Kabel lesen sich als Region (orange); verdrahte Punkte hinein, und sie lesen sich blau. Die Farbe, die du siehst, ist der *lebende* Typ — sodass ein `any`-Kabel dir immer noch genau sagt, was es trägt.

## Kabeldicke — ein Wert vs. eine Liste

<p align="center"><a href="../images/de/diagrams/wire-thickness-legend.png"><img src="../images/de/diagrams/wire-thickness-legend.png" width="260" alt="Ein dünnes Kabel (ein einzelner Wert) über einem dicken Kabel (eine Liste — durchscheinende Hülle um einen soliden Kern)"></a></p>

Farbe sagt dir, *welchen Typ* ein Kabel trägt; **Dicke sagt dir, *wie viele*.** Ein Kabel, das einen **einzelnen Wert** trägt, ist eine dünne Linie. Ein Kabel, das **mehr als eines** trägt — mehrere Punkte, einen ganzen Satz von Kacheln — wird **dick** gezeichnet, als durchscheinende Hülle um einen soliden Kern.

Ein dickes Kabel ist dein Hinweis, dass eine **Liste** sich diese Verbindung entlangbewegt, kein einzelnes Element — was zählt, weil eine Operation, die auf eine Liste gelegt wird, über jedes Element darin angewendet wird.

> [!TIP]
> Wenn ein Kabel schwerer aussieht als seine Nachbarn, trägt es eine Liste. Dicke Kabel nachgelagert von einem Knoten wie [Sammeln](node-collect) oder einem [Muster](node-array) sagen dir, dass die Liste die Operation überstanden hat.

## Verwandte Themen

- [Wie der Knotengraph funktioniert](overview) — Knoten, Sockel, Kabel und Live-Auswertung
- [Knoten hinzufügen & verbinden](adding-nodes)
- [Datentyp-Referenz](data-types)
