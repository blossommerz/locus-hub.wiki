<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Rechnen

‹ Vorherige: [Nach Muster behalten](node-keep-by-pattern) | Nächste: [XY trennen](node-separate-xy) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-math.png" width="60" alt="Rechnen-Knotensymbol">&nbsp;&nbsp;&nbsp;Rechnen (Knoten)</h1>

*Zwei Zahlen kombinieren (Addieren / Subtrahieren / Multiplizieren / Dividieren / Modulo / Potenz) aus einem Inline-Aufklappmenü; schützt vor Division durch null und nicht-endlichen Ergebnissen. Listenfähig.*

<p align="center"><a href="../images/de/diagrams/node-math.png"><img src="../images/de/diagrams/node-math.png" width="334" alt="Rechnen-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Rechnen


## Eingänge

- **A** (Zahl) — der erste Operand.
- **B** (Zahl) — der zweite Operand.

## Ausgänge

- **Ergebnis** (Zahl) — A und B, kombiniert durch die gewählte Operation.

> [!NOTE]
> **Modulo** gibt den Rest von A ÷ B zurück und **umläuft immer positiv** (anders als ein rohes `%`), sodass es sicher ist, einen Index oder einen negativen Versatz wieder in den Bereich zu wickeln — ein Wert knapp unter 0 kommt knapp unter B heraus, nicht negativ.
>
> **Potenz** hebt A auf die B (`A^B`) — sodass `A ^ 0.5` eine Quadratwurzel ist, der Trick, den das Rezept [Phyllotaxis](phyllotaxis) nutzt, um seinen Radius gleichmäßig wachsen zu lassen.

## Listenfähig

A und B müssen keine einzelnen Zahlen sein. Speise eine **Liste** in eines von beiden ein, und Rechnen wendet die Operation darauf an: eine Liste gegen einen Skalar **broadcastet** (der Skalar gilt für jedes Element), und zwei Listen werden **index-für-index gepaart** (bis zur kürzeren). Genau so wird aus einer [Reihe](node-series) von Indizes eine ganze Liste von Winkeln oder Radien in nur einem Knoten. Siehe [Listen & Sammlungen](lists-collections).
