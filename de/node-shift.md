<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Zyklisch verschieben

‹ Vorherige: [Umkehren](node-reverse) | Nächste: [Sortieren](node-sort) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-shift.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-shift.png" width="60" alt="Zyklisch verschieben-Knotensymbol">&nbsp;&nbsp;&nbsp;Zyklisch verschieben (Knoten)</h1>

*Die Reihenfolge einer Liste um einen Betrag drehen, umlaufend.*

<p align="center"><a href="../images/de/diagrams/node-shift.png"><img src="../images/de/diagrams/node-shift.png" width="334" alt="Zyklisch verschieben-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Zyklisch verschieben

## Eingänge

- **Geometrie** (beliebig) — die zu drehende Liste.
- **Betrag** (Zahl, editierbar — Standard 1) — um wie viele Plätze gedreht wird. **Positiv verschiebt vordere Elemente nach hinten**; es läuft um, sodass nichts verloren geht.

## Ausgänge

- **Geometrie** (beliebig) — dieselben Elemente in gedrehter Reihenfolge.

## Wofür Zyklisch verschieben da ist

Rotiert eine Liste, ohne etwas zu verlieren: mit **Betrag 1** wandert Element 0 nach hinten, Element 1 wird das erste, und so weiter, umlaufend. Verwende es, um ein indexgesteuertes Muster **umzuphasen**, oder um zwei Listen aufeinander abzustimmen, die ein [Platzieren](node-place)- oder Varianten-Knoten index-für-index liest — schiebe eine, bis die Paarung passt.

## Verwandt

- [Umkehren](node-reverse) — kehrt die Reihenfolge um, statt sie zu drehen
- [Sortieren](node-sort) — nach einem gemessenen Schlüssel neu ordnen
- [Listen & Sammlungen](lists-collections) — wie eine Liste auf einem Kabel reist
