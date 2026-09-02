<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Länge

‹ Vorherige: [Abstand](node-distance) | Nächste: [Winkel](node-angle) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-length.png" width="60" alt="Länge-Knotensymbol">&nbsp;&nbsp;&nbsp;Länge (Knoten)</h1>

*Die Gesamtlänge der Eingangskurven: ein Segment, ein Bogen oder der Umfang einer ganzen Kontur (Linien- + Bogenstücke summiert).*

<p align="center"><a href="../images/de/diagrams/node-length-effect.png"><img src="../images/de/diagrams/node-length-effect.png" width="440" alt="Eine wellige Kontur, deren Gesamtlänge als Akzentwert ausgelesen wird, 41,2 mm."></a></p>

<p align="center"><a href="../images/de/diagrams/node-length.png"><img src="../images/de/diagrams/node-length.png" width="334" alt="Länge-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Länge


## Eingänge

- **Geometrie** (beliebig) — die zu messende Kurvengeometrie.

## Ausgänge

- **Länge** (Zahl) — die Gesamtlänge der Eingangskurven (Segmente + Bögen summiert), in **mm**.

## Was Länge misst

**Länge** summiert die Länge jedes Kurvenstücks in der Geometrie und passt sich so an, was du hineingibst:

- **Ein Segment** — der geradlinige Abstand zwischen seinen Enden.
- **Ein Bogen** — seine wahre Bogenlänge (Radius × überstrichener Winkel).
- **Eine ganze Kontur** — der summierte Umfang all ihrer Linien- und Bogenstücke (die schließende Kante bei einer geschlossenen Kontur eingeschlossen).

Lose Punkte tragen nichts bei.
