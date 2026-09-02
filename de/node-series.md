<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Reihe

‹ Vorherige: [Fläche](node-area) | Nächste: [Sammeln](node-collect) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-series.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-series.png" width="60" alt="Reihe-Knotensymbol">&nbsp;&nbsp;&nbsp;Reihe (Knoten)</h1>

*Eine Liste gleichmäßig gestufter Zahlen — die Indexfolge, über die indexgesteuerte Muster abbilden.*

<p align="center"><a href="../images/de/diagrams/node-series.png"><img src="../images/de/diagrams/node-series.png" width="334" alt="Reihe-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Reihe


## Eingänge

- **Anzahl** (Zahl) — wie viele Werte ausgegeben werden (Standard 100).
- **Anfang** (Zahl) — der erste Wert (Standard 0).
- **Schritt** (Zahl) — die Schrittweite zwischen den Werten (Standard 1).

## Ausgänge

- **Werte** (Zahl) — eine **Liste**: `Anfang, Anfang+Schritt, Anfang+2·Schritt, …`, `Anzahl` Werte. Eine `Anzahl` von 0 oder weniger ergibt eine leere Liste.

## Wofür Reihe da ist

**Reihe** ist der eine Knoten, der eine reine Zahlenfolge erzeugt — eine Indexliste `0, 1, 2, … N−1` (mit Anfang 0, Schritt 1). Speise sie in **Rechnen**-Knoten, die Listen verarbeiten, um Indizes in Winkel, Radien, Anzahlen zu verwandeln — was auch immer das Muster braucht — und in jeden Knoten, der über eine Liste abbildet ([Punkt: Polar](node-point-polar) und die Transformieren-Eingänge).

Eine Liste reist auf einem dicken Kabel. Das ist es, was indexgesteuerte Muster mit parametrischer Anzahl möglich macht — ändere **Anzahl**, und das ganze Muster skaliert mit.

## Verwandt

- [Punkt: Polar](node-point-polar) — Punkte aus Listen-Radien/-Winkeln bauen
- [Rechnen](node-math) — eine Operation über eine Liste abbilden
- [Listen & Sammlungen](lists-collections)
- [Phyllotaxis](phyllotaxis) — das Vorzeigerezept
