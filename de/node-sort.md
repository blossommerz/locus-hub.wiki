<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Sortieren

‹ Vorherige: [Zyklisch verschieben](node-shift) | Nächste: [Duplikate entfernen](node-dedupe) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-sort.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-sort.png" width="60" alt="Sortieren-Knotensymbol">&nbsp;&nbsp;&nbsp;Sortieren (Knoten)</h1>

*Elemente nach einem geometrischen Schlüssel ordnen.*

<p align="center"><a href="../images/de/diagrams/node-sort.png"><img src="../images/de/diagrams/node-sort.png" width="334" alt="Sortieren-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Sortieren

## Eingänge

- **Geometrie** (beliebig) — die zu sortierende Liste.
- **Nach** (Zahl, editierbar — Standard 0) — der Sortierschlüssel: **0** Fläche · **1** X · **2** Y · **3** Radius (Abstand vom Ursprung) · **4** Winkel (um den Ursprung).
- **Absteigend** (boolesch) — kehrt die Reihenfolge um, sodass das größte / nach Schlüssel letzte zuerst kommt.

## Ausgänge

- **Geometrie** (beliebig) — dieselben Elemente, neu geordnet nach dem Schlüssel.

## Wofür Sortieren da ist

Ordnet eine Liste nach einer **gemessenen Eigenschaft** neu, statt nach Position: Fläche, Position (X oder Y), Abstand vom Ursprung oder Winkel um ihn herum. Tippe die Nummer des Schlüssels in **Nach**; kippe **Absteigend**, um die Richtung umzukehren.

Sortieren **nach Winkel** ist der schnelle Weg, eine verstreute Menge von Punkten oder Kacheln in eine saubere Rundum-Reihenfolge zu bringen, bevor sie in ein [Polygon](node-polygon) oder [Platzieren](node-place) verdrahtet werden — der Unterschied zwischen einem ordentlichen Ring und einem Wirrwarr. Sortieren **nach Fläche** lässt einen nachgelagerten [Bereich behalten](node-keep-range)-Knoten zum Beispiel die drei größten Flächen greifen.

## Verwandt

- [Umkehren](node-reverse) · [Zyklisch verschieben](node-shift) — die anderen Listen-Reihenfolge-Knoten
- [Fläche](node-area) — das Maß hinter dem Fläche-Schlüssel
- [Bereich behalten](node-keep-range) — die Top-N nach dem Sortieren nehmen
- [Listen & Sammlungen](lists-collections) — wie eine Liste auf einem Kabel reist
