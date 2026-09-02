<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Strahl zerlegen

‹ Zurück: [Linie zerlegen](node-explode-line) | Weiter: [Bogen zerlegen](node-explode-arc) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1>Strahl zerlegen (Knoten)</h1>
<!-- icon pending: ../images/icons/node-explode-ray.png — Blossom to design + upload -->

*Der Ursprung und ein Punkt entlang eines Strahls (Ursprung, Durch).*

<p align="center"><a href="../images/de/diagrams/node-explode-ray-effect.png"><img src="../images/de/diagrams/node-explode-ray-effect.png" width="460" alt="Ein Strahl mit seinen Punkten Ursprung und Durch als Akzentpunkte extrahiert."></a></p>

<p align="center"><a href="../images/de/diagrams/node-explode-ray.png"><img src="../images/de/diagrams/node-explode-ray.png" width="334" alt="Strahl zerlegen – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Strahl zerlegen


Ein Strahl merkt sich den echten zweiten Punkt, durch den er gezeichnet wurde, daher liefert Strahl zerlegen diesen tatsächlichen Punkt zurück — nicht einen künstlichen Schritt eine Einheit weit entlang der Richtung des Strahls.

> [!NOTE]
> Der Eingangssockel ist vom Typ `beliebig` (grauer Platzhalter), nicht strahlspezifisch — siehe [Segment zerlegen](node-explode-segment) dafür, warum die gesamte Zerlegen-Familie so funktioniert.

## Eingänge

- **Strahl** (beliebig) — der zu zerlegende Strahl.

## Ausgänge

- **Ursprung** (Punkt) — der Startpunkt des Strahls.
- **Durch** (Punkt) — ein Punkt entlang der Richtung des Strahls.
