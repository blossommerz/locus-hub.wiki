<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Bereinigen

‹ Zurück: [Scheitel verschweißen](node-weld-vertices) | Weiter: [Außenkanten auswählen](node-select-outer-edges) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-cleanup.png" width="60" alt="Bereinigen – Knotensymbol">&nbsp;&nbsp;&nbsp;Bereinigen (Knoten)</h1>

*Nadel-/Splitter-Artefakte entfernen: zusammenfallende Scheitel verschweißen, Spitzen entfernen (die Whisker, die ein fast-tangentialer boolescher Zuschnitt hinterlässt) und Konturen unter einer Mindestfläche verwerfen.*

<p align="center"><a href="../images/de/diagrams/node-cleanup-effect.png"><img src="../images/de/diagrams/node-cleanup-effect.png" width="520" alt="Ein unordentliches Polygon mit einer dünnen Whisker-Spitze, bereinigt zu einem sauberen Akzent-Polygon."></a></p>

<p align="center"><a href="../images/de/diagrams/node-cleanup.png"><img src="../images/de/diagrams/node-cleanup.png" width="334" alt="Bereinigen – Knotendiagramm"></a></p>

Jeder Durchlauf schaltet ein/aus.

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Bereinigen


## Eingänge

- **Geometrie** (beliebig) — die zu bereinigende Geometrie.
- **Toleranz** (Zahl) — die Verschweiß-/Whisker-Größe; wie nah als zusammenfallend gilt.
- **Punkte verschweißen** (an/aus) — zusammenfallende Scheitel verschmelzen.
- **Spitzen entfernen** (an/aus) — Nadel-Whisker und Überstand-Spitzen zurückziehen.
- **Spitze** (Zahl) — die größte zurückzuziehende Überstand-Spitze.
- **Min. Fläche** (an/aus) — Konturen unter einer Mindestfläche verwerfen.
- **Fläche** (Zahl) — die kleinste zu behaltende Kontur-Fläche, in **mm²**.
- **Spitzen abstumpfen** (an/aus) — echte scharfe Zacken flach kappen.
- **Abstumpfen** (Zahl) — wie weit jede Zacke zurückgeschnitten wird.

## Ausgänge

- **Geometrie** (beliebig) — die bereinigte Geometrie.

## Siehe auch

- **In der Modellansicht:** [Aufräumen](edit-cleanup) — dieselbe Bereinigung aus dem Bearbeiten-Menü ausführen.
