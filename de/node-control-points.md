<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Kontrollpunkte

‹ Zurück: [Scheitel](node-vertices) | Weiter: [Nach Typ trennen](node-separate-by-type) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-control-points.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-control-points.png" width="60" alt="Kontrollpunkte – Knotensymbol">&nbsp;&nbsp;&nbsp;Kontrollpunkte (Knoten)</h1>

*Die Bézier-Kontrollpunkte aller kubischen Kanten, als Punkte.*

<p align="center"><a href="../images/de/diagrams/node-control-points-effect.png"><img src="../images/de/diagrams/node-control-points-effect.png" width="560" alt="Eine kubische Bézierkurve zwischen zwei hohlen Ankerpunkten; jeder Anker hat eine gestrichelte Griff-Linie zu einem gefüllten Kontrollpunkt abseits der Kurve."></a></p>

<p align="center"><a href="../images/de/diagrams/node-control-points.png"><img src="../images/de/diagrams/node-control-points.png" width="334" alt="Kontrollpunkte – Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Kontrollpunkte

## Eingänge

- **Geometrie** (beliebig) — die Geometrie, deren Kurvengriffe du willst.

## Ausgänge

- **Punkte** (Punkt) — ein Punkt an jedem der beiden Kontrollgriffe jeder kubischen Kante, als Liste. **Leer** bei Linien- und Bogenkanten, die keine Griffe haben.

## Wofür Kontrollpunkte gedacht ist

Wo [Scheitel](node-vertices) dir die *Ecken* einer Form liefert, liefert dir Kontrollpunkte ihre *Kurvengriffe* — die kurvenfremden Bézier-Kontrollpunkte, die jede kubische Kante formen. Gerade Kanten und Bogenkanten tragen keine Griffe, daher liefert der Knoten für rein lineare/Bogen-Geometrie nichts (etwa eine saubere [Aufteilen](node-split)-Ausgabe).

Färbe sie anders als Scheitel ein und zeige beide Punktsets gemeinsam in der Vorschau, um eine Kurve zu lesen: Ecken auf dem Pfad, Griffe, die davon wegziehen.

## Siehe auch

- [Scheitel](node-vertices) — die Eckpunkte, das Gegenstück zu den Griffen
- [Vorschau](node-preview) — beide Punktsets anzeigen, um die Form einer Kurve zu lesen
