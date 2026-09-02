<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › Spiegeln

‹ Vorherige: [Skalieren](node-scale) | Nächste: [Versatz](node-offset) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-mirror.png" width="60" alt="Spiegeln-Knotensymbol">&nbsp;&nbsp;&nbsp;Spiegeln (Knoten)</h1>

*Spiegelt Geometrie an einer Achsenlinie durch Achsenanfang → Achsenende; Original behalten behält das Original neben der Spiegelung.*

<p align="center"><a href="../images/de/diagrams/node-mirror-effect.png"><img src="../images/de/diagrams/node-mirror-effect.png" width="520" alt="Spiegeln-Effekt: eine Eingangsform, gespiegelt über die Achse zu ihrem seitenverkehrten Zwilling — das Original in neutraler Tinte, die Spiegelung in Akzentfarbe, und die Achse von Achsenanfang bis Achsenende verlaufend."></a></p>

<p align="center"><a href="../images/de/diagrams/node-mirror.png"><img src="../images/de/diagrams/node-mirror.png" width="334" alt="Spiegeln-Knotendiagramm"></a></p>

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Spiegeln


## Eingänge

- **Geometrie** (beliebig) — die zu spiegelnde Form.
- **Achsensegment** (beliebig) — ein Segment, an dem gespiegelt wird; verdrahte dies *oder* die beiden Achsenpunkte unten. Ein verdrahtetes Segment hat Vorrang vor den Punkten.
- **Achsenanfang** (Punkt) — erster Punkt, der die Spiegelachse festlegt, verwendet, wenn kein Achsensegment verdrahtet ist; Standard ist der Ursprung.
- **Achsenende** (Punkt) — zweiter Punkt, der die Spiegelachse festlegt; Standard ist die Y-Achse.
- **Original behalten** (An/Aus) — behält zusätzlich das Original neben der Spiegelung.

## Ausgänge

- **Geometrie** (beliebig) — die gespiegelte Kopie (plus das Original bei Original behalten), jede ihre eigene Gruppe.

## Siehe auch

- [SpiegelnVariante](node-mirrorvariant) — spiegelt bei jeder Kopie ein anderes Mitglied einer Sammlung statt einer festen Form.
- [Transformieren-Knoten](nodes-transform)
