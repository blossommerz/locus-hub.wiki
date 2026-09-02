<!-- breadcrumb -->
[Start](Home) › Wie der Knotengraph funktioniert

‹ Vorherige: [Grundlagen der visuellen Programmierung](visual-programming) | Nächste: [Sockel & Kabel](sockets-and-wires) ›

# Das Knotenfenster

<!-- /breadcrumb -->

# Wie der Knotengraph funktioniert

*Verstehe Knoten, Sockel, Kabel und Live-Auswertung in Locus Studio.*

In Locus Studio baust du ein Muster, indem du kleine Bausteine namens **Knoten** miteinander verdrahtest. Jeder Knoten erledigt eine Aufgabe — erzeugt eine Zahl, dreht eine Form, sammelt Elemente in einer Liste — und du verbindest sie so, dass das Ergebnis des einen in das nächste einfließt. Die ganze Anordnung ist dein Rezept, und es bleibt live: ändere einen Wert, und alles, was davon abhängt, aktualisiert sich.

## Knoten und Sockel

Jeder Knoten hat **Eingangssockel** auf seiner linken und **Ausgangssockel** auf seiner rechten Seite. Kabel tragen einen Wert aus dem Ausgang eines Knotens in den Eingang eines anderen. Ein Eingang hält ein einziges Kabel — das Verbinden eines neuen ersetzt, was zuvor dort war. Wenn ein Eingang kein Kabel hat, fällt er auf den Wert zurück, den du direkt hineintippst, sodass viele Knoten verwendbar sind, ohne dass irgendetwas verdrahtet wird.

Verbindungen können sich nicht auf sich selbst zurückschleifen. Der Knotengraph fließt immer vorwärts, von Quellen zu Ergebnissen.

## Typisierte Sockel und Kabel

Sockel sind **typisiert**, sodass nur kompatible Dinge sich verbinden, und Locus kodiert den Typ in das *Aussehen* von Sockel und Kabel: jeder Typ hat seine eigene Farbe und Form, ein **Kabel wird in der Farbe des Typs gezeichnet, den es trägt**, und die **Dicke** eines Kabels sagt dir, wie viele Dinge es trägt — dünn für einen einzelnen Wert, dick (eine durchscheinende Ummantelung um einen soliden Kern) für eine ganze Liste. Ein **beliebig**-Sockel übernimmt den *aktuellen* Typ von allem, was durch ihn fließt, sodass du verfolgen kannst, was ein Kabel trägt, nur indem du hinschaust.

Die vollständige Legende — jede Sockelfarbe und -form, und das dünne-vs-dicke Kabel — ist auf der Seite **[Sockel & Kabel](sockets-and-wires)**.

## Geometrie hinein- und herausbekommen

Knoten arbeiten mit abstrakten Werten, also muss deine gezeichnete Geometrie in den Knotengraphen hinein- und wieder herausgelangen. Ein **Referenz**-Knoten zieht eine Form aus deinem Modell in den Knotengraphen als etwas, mit dem die Knoten arbeiten können, und ein **Realisieren**-Schritt schickt das Ergebnis des Knotengraphen zurück in dein Modell als fertige Geometrie. Siehe [Realisieren und Referenz](realize) dafür, wie diese Übergabe funktioniert.
