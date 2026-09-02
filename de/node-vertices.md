<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Scheitel

‹ Vorherige: [Rechteck / Polygon zerlegen](node-explode-polygon) | Nächste: [Kontrollpunkte](node-control-points) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-vertices.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-vertices.png" width="60" alt="Scheitel-Knotensymbol">&nbsp;&nbsp;&nbsp;Scheitel (Knoten)</h1>

*Die Eckpunkte einer Region oder Kurve, als Punkte.*

<p align="center"><a href="../images/de/diagrams/node-vertices-effect.png"><img src="../images/de/diagrams/node-vertices-effect.png" width="520" alt="Ein Fünfeck mit einem markierten Punkt an jeder seiner fünf Ecken; eine Anmerkung weist darauf hin, dass jede Ecke ein Punkt wird."></a></p>

<p align="center"><a href="../images/de/diagrams/node-vertices.png"><img src="../images/de/diagrams/node-vertices.png" width="334" alt="Scheitel-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Scheitel

## Eingänge

- **Geometrie** (beliebig) — die Region oder Kurve, deren Ecken du willst.

## Ausgänge

- **Punkte** (Punkt) — ein Punkt an jeder Konturecke (Scheitel), als Liste.

## Wofür Scheitel da ist

Scheitel zieht die Eckpunkte von allem heraus, was du hineingibst. Es ist vor allem ein **Inspektionswerkzeug**: verdrahte es in eine [Vorschau](node-preview) mit eingeschalteten **Zahlen**, und du kannst eine Konstruktion zurücklesen — ihre Ecken zählen oder **zusammenfallende/doppelte Scheitel** aufspüren, die übereinander sitzen, jene Art, die [Verrundung](node-fillet) oder ein Boolean zum Fehlschlagen bringt. (Wenn du sie findest, ist [Scheitel verschweißen](node-weld-vertices) die Lösung.)

Färbe es anders als [Kontrollpunkte](node-control-points), um die Ecken einer Form von ihren Kurvengriffen zu unterscheiden.

## Verwandt

- [Kontrollpunkte](node-control-points) — die Bézier-Griffe, das Gegenstück zu den Ecken
- [Scheitel verschweißen](node-weld-vertices) — die doppelten Scheitel verschmelzen, die Scheitel dir zu finden hilft
- [Vorschau](node-preview) — schalte Zahlen ein, um die Punkte zu inspizieren
