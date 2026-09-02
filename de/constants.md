<!-- breadcrumb -->
[Home](Home) › Konstanten & Einheitenumrechnungen

‹ Zurück: [Listen & Sammlungen](lists-collections) | Weiter: [Übersicht](node-library) ›

# Das Knotenfenster

<!-- /breadcrumb -->

# Konstanten & Einheitenumrechnungen

*Benannte Werte, die du direkt in den Knotengraphen fallen lassen kannst — mathematische Konstanten und Millimeter-↔-Arbeitseinheit-Umrechnungen — einfach durch Eingabe ihres Namens.*

Tippe in der Knotenpalette den **Namen** einer Konstante und drücke Enter: Locus legt einen [Zahl](node-number)-Knoten mit diesem Wert ab, benannt nach der Konstante. Die Namen werden **unscharf abgeglichen**, sodass wenige Buchstaben genügen (`gold` → `goldenAngle`, `mmto` → die Familie mm-zu-Einheit). Siehe [Knoten hinzufügen & verbinden](adding-nodes) für die Schnelleingabe-Palette.

## Mathematische Konstanten

| Name | Wert | Anmerkungen |
|---|---|---|
| `pi` | 3,14159… | π |
| `tau` | 6,28319… | 2π — eine volle Umdrehung; `tau / N` teilt den Kreis in N |
| `e` | 2,71828… | Eulersche Zahl |
| `phi` | 1,61803… | der goldene Schnitt |
| `sqrt 2` | 1,41421… | |
| `sqrt 3` | 1,73205… | |
| `sqrt 5` | 2,23607… | |
| `silver` | 2,41421… | das silberne Verhältnis, 1 + √2 |
| `goldenAngle` | 137,50776° | in **Grad**, passend zu Drehen's Winkel° |

## Einheitenumrechnungs-Konstanten

Da [Knotenzahlen immer in Millimetern](preferences#the-node-graph-is-always-millimeters) sind, rechnen diese Konstanten in deine **Arbeitseinheit** um und zurück. Multipliziere einen Wert mit eins, um ihn über Einheiten hinweg zu übertragen.

| Name | Wert | Verwendung |
|---|---|---|
| `intomm` | 25,4 | Zoll → mm |
| `mmtoin` | 0,03937… | mm → Zoll |
| `fttomm` / `mmtoft` | 304,8 / 0,00328… | Fuß ↔ mm |
| `mtomm` / `mmtom` | 1000 / 0,001 | Meter ↔ mm |
| `sqintosqmm` / `sqmmtosqin` | 645,16 / 0,00155… | Quadratzoll ↔ mm² |

Dieselben vier (Länge in beide Richtungen, Fläche in beide Richtungen) existieren für jede Nicht-mm-Einheit, und jede neue Einheit, die zur App hinzugefügt wird, bekommt ihren Satz automatisch.

---

## Beispiele

### `goldenAngle` — eine Phyllotaxis-Streuung

<p align="center"><a href="../images/de/diagrams/const-golden-angle.png"><img src="../images/de/diagrams/const-golden-angle.png" width="100%" alt="Eine Phyllotaxis-Sonnenblumenstreuung — Punkte platziert bei aufeinanderfolgenden 137,5°-Drehungen, Radius wachsend mit der Quadratwurzel des Index"></a></p>

Platziere jedes Element `goldenAngle` weiter herum als das letzte, und die Drehungen fluchten nie — die gleichmäßige, nicht wiederholende Streuung, die eine Sonnenblume packt. **Knoten-Aufbau:** [Reihe](node-series) → [Rechnen](node-math) × `goldenAngle` (die Winkel) und Rechnen `^ 0,5` × Abstand (die Radien) → [Punkt: Polar](node-point-polar) → [Platzieren](node-place). Vollständiger Durchgang auf der Seite [Phyllotaxis](phyllotaxis).

### `tau` — gerade N-fache Symmetrie

<p align="center"><a href="../images/de/diagrams/const-tau.png"><img src="../images/de/diagrams/const-tau.png" width="60%" alt="Ein Pfeil, gedreht um tau über 6, zu einer sauberen sechsfachen Rosette"></a></p>

Eine volle Drehung ist `tau`, sodass `tau / N` den Kreis in genau N teilt — kein Tippen von 60 und Hoffen. **Knoten-Aufbau:** [Zahl](node-number) `tau` → [Rechnen](node-math) (÷ 6) → [Drehen](node-rotate) (Winkel° aus dem Ergebnis, Wiederholen 6, Zentrum im Ursprung) → eine saubere sechsfache Rosette.

### `mmtoin` — in Zoll arbeiten

<p align="center"><a href="../images/de/diagrams/const-unit-convert.png"><img src="../images/de/diagrams/const-unit-convert.png" width="80%" alt="Ein Wert von 25,4 mm multipliziert mit mmtoin ergibt 1,00 in"></a></p>

Der Knotengraph ist immer in Millimetern; multipliziere einen Wert mit `mmtoin`, um ihn in Zoll zu lesen oder zu exportieren (`intomm` geht den anderen Weg, `sqmmtosqin` für Flächen). **Knoten-Aufbau:** der Wert → [Rechnen](node-math) (× `mmtoin`).

## Verwandt

- [Knoten hinzufügen & verbinden](adding-nodes) — die Schnelleingabe-Palette · [Rechnen](node-math) · [Phyllotaxis](phyllotaxis)
