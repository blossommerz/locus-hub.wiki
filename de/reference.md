<!-- breadcrumb -->
[Home](Home) › Referenz

‹ Zurück: [Realisieren](realize) | Weiter: [Backen](bake) ›

# Brücke zwischen Modellieren und Knoten

<!-- /breadcrumb -->

# Referenz — Modell in den Knotengraphen

*Der Referenz-Knoten speist ein Modellobjekt als lebenden Zeiger in den Knotengraphen ein.*

**Referenz** ist der andere Brückenknoten. Er ist ein **lebender Zeiger auf ein Modellobjekt**,
der die Geometrie dieses Objekts in den Knotengraphen einspeist. Zeichne ein Motiv von Hand, referenziere es, und
der Knotengraph kann es anordnen, transformieren und variieren.

## Eine Referenz erstellen

Referenz hat keinen Knopf im Hinzufügen-Menü — du erstellst eine aus einer Auswahl:

1. Wähle ein oder mehrere Objekte im Modellierfenster aus (Leinwand oder Ebenen-Bedienfeld).
2. Führe **Referenz in Knoten** aus (Bearbeiten-Menü oder Befehlspalette).

Ein Referenz-Knoten erscheint im Knotengraphen für deine Auswahl, beschriftet mit dem Namen
des Objekts.

## Das Auswählen einer Gruppe referenziert das Ganze

Das Referenzieren einer **Gruppe** gibt dir einen Referenz-Knoten, der sich auf die kombinierte
Geometrie der Gruppe auflöst — nicht einen Knoten pro Mitglied. Ein direkt ausgewähltes Mitglied referenziert sich weiterhin
für sich allein. Du wählst also die Granularität durch das, was du auswählst.

## Es ist eine lebende Verbindung

Weil eine Referenz ein Zeiger ist, aktualisiert das Bearbeiten des Modellobjekts das, was in den
Knotengraphen fließt. Und die Verbindung wird in beide Richtungen verfolgt: **Das Löschen des Modellobjekts entfernt auch den
Referenz-Knoten**, der darauf zeigte (ein baumelnder Zeiger würde sich zu nichts auflösen).
Das Löschen des Referenz-Knotens hingegen löscht nie das Objekt — er ist nur ein
Zeiger.

## Die passende Richtung

Das Gegenstück zu Referenz ist **[Realisieren](realize)**: Referenz richtet den Knotengraphen
auf reale Geometrie; Realisieren macht Geometrie des Knotengraphen real.
