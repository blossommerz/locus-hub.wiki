<!-- breadcrumb -->
[Start](Home) › [Anzeige](nodes-display) › Stil

‹ Vorherige: [Anzeige](nodes-display) | Nächste: [Vorschau](node-preview) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-style.png" width="60" alt="Stil-Knotensymbol">&nbsp;&nbsp;&nbsp;Stil (Knoten)</h1>

*Füllung / Kontur / Konturbreite auf Geometrie stempeln; es reist durch Transformationen mit und materialisiert sich mit der Form im Modell (Konturbreite 0 = keine Kontur).*

<p align="center"><a href="../images/de/diagrams/node-style-effect.png"><img src="../images/de/diagrams/node-style-effect.png" width="560" alt="Stil-Effekt: ein schlichtes weiß gefülltes Polygon wird zu einer goldgefüllten, terrakottafarben umrandeten Form, mit den Eingängen Füllung, Kontur und Konturbreite auf dem gestylten Ergebnis benannt."></a></p>

<p align="center"><a href="../images/de/diagrams/node-style.png"><img src="../images/de/diagrams/node-style.png" width="334" alt="Stil-Knotendiagramm"></a></p>

**Kategorie:** [Anzeige](nodes-display) · **Hinzufügen-Menü:** Anzeige ▸ Stil


## Eingänge

- **Geometrie** (beliebig) — die Form, auf die der Stil gestempelt wird.
- **Füllung** (Farbe) — tönt das Innere der Region. Eine Farbe mit weniger als voller Deckkraft (ihr Alpha im Farbwähler des [Farbe](node-color)-Knotens) wird durchscheinend gerendert.
- **Kontur** (Farbe) — färbt den Umriss oder die offene Kurve. Dasselbe Alpha-Verhalten wie Füllung: eine durchscheinende Konturfarbe wird durchscheinend gerendert.
- **Konturbreite** (Zahl) — die Konturbreite in mm; 0 = keine Kontur.
- **Strich** (Zahl) — die Strichlänge in mm; 0 lässt es ungestrichelt.
- **Lücke** (Zahl) — die Lückenlänge in mm zwischen den Strichen.

## Ausgänge

- **Geometrie** (beliebig) — dieselbe Geometrie mit angehängtem Stil.
