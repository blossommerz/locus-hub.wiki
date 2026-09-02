<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Linie zerlegen

‹ Zurück: [Segment zerlegen](node-explode-segment) | Weiter: [Strahl zerlegen](node-explode-ray) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1>Linie zerlegen (Knoten)</h1>
<!-- icon pending: ../images/icons/node-explode-line.png — Blossom to design + upload -->

*Die zwei definierenden Punkte einer unendlichen Linie (Punkt 1, Punkt 2).*

<p align="center"><a href="../images/de/diagrams/node-explode-line-effect.png"><img src="../images/de/diagrams/node-explode-line-effect.png" width="460" alt="Eine unendliche Linie mit ihren zwei definierenden Punkten als Akzentpunkte extrahiert, Punkt 1 und Punkt 2, die Linie läuft an ihnen vorbei."></a></p>

<p align="center"><a href="../images/de/diagrams/node-explode-line.png"><img src="../images/de/diagrams/node-explode-line.png" width="334" alt="Linie zerlegen – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Linie zerlegen


Eine unendliche Konstruktionslinie wird weit über ihre beiden definierenden Punkte hinaus gezeichnet, aber sie merkt sich diese — Linie zerlegen liefert diese **ursprünglichen** zwei Punkte zurück, nicht die weit verlängerten Enden. (Wenn eine Linie keine gespeicherten definierenden Punkte hat, greift sie auf die gezeichneten Endpunkte zurück.)

> [!NOTE]
> Der Eingangssockel ist vom Typ `beliebig` (grauer Platzhalter), nicht linienspezifisch — siehe [Segment zerlegen](node-explode-segment) dafür, warum die gesamte Zerlegen-Familie so funktioniert.

## Eingänge

- **Linie** (beliebig) — die zu zerlegende unendliche Linie.

## Ausgänge

- **Punkt 1** (Punkt) — der erste definierende Punkt der Linie.
- **Punkt 2** (Punkt) — der zweite definierende Punkt der Linie.
