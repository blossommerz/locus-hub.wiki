<!-- breadcrumb -->
[Home](Home) › Feldbewusste Knoten

‹ Zurück: [Die Halbton-Pipeline](pipeline) | Weiter: [Die .locus-Datei](locus-format) ›

# Bildgesteuerte Felder

<!-- /breadcrumb -->

# Feldbewusste Knoten

*Welche Knoteneingänge ein Wert-Feld akzeptieren, sodass ein Bild sie pro Element steuern kann.*

<p align="center"><a href="../images/de/diagrams/field-nodes-effects.png"><img src="../images/de/diagrams/field-nodes-effects.png" width="100%" alt="Sechs Felder, dasselbe radiale Bildfeld steuert in jedem einen anderen feldbewussten Knoten: Skalieren (nach Helligkeit dimensionierte Quadrate), Kreisradius (Kreise), Drehen (gedrehte Quadrate), Rechteckbreite (breiter werdende Balken), Versatz (verschachtelte Umrisse) und Drehen und Skalieren (Markierungen, die sowohl wachsen als auch drehen) — größer zur hellen Mitte hin, zu nichts schrumpfend an den dunklen Rändern"></a></p>

Ein **Wert-Feld** ist eine Zahl, die über den Raum hinweg variiert (siehe
[Die Halbton-Pipeline](pipeline)). Bestimmte Knoteneingänge akzeptieren ein Feld
anstelle einer einzelnen Zahl — tun sie das, tastet der Knoten das Feld **einmal pro Element** ab,
sodass jede Form in einer Liste ihren eigenen Wert basierend auf ihrer Position erhält.

*Ein Bild, sechs Ergebnisse — dasselbe Feld, in jedem Feld in einen anderen Knoten verdrahtet. Jede Form tastet das Feld an ihrer eigenen Position ab, sodass der Effekt zur hellen Mitte hin anschwillt und an den dunklen Rändern verblasst.*

## Eingänge, die ein Feld lesen

- **Skalieren** — Faktor pro Element (um den Schwerpunkt jedes Elements). Der klassische Halbton-
  Treiber.
- **Versatz** — Versatzabstand pro Element.
- **Kreis** — Radius pro Element.
- **Drehen** — Winkel (in Grad) pro Element.
- **Rechteck** — gerichtete Breite pro Element.
- **Platzieren** — die Drehung und Skalierung, die auf jeden Stempel angewendet wird, abgetastet an
  jedem Zielpunkt.

## Wie du es erkennst

Akzeptiert ein numerischer Eingang ein Feld, „funktioniert es einfach", ein Feld hineinzuverdrahten —
der Wert wird pro Element statt einheitlich. Verdrahte stattdessen eine einfache Zahl, und der Eingang
verhält sich normal (derselbe Wert überall).

> [!CAUTION]
> **Die Liste wächst**
> Mit der Zeit werden mehr Eingänge feldbewusst (Verrundungs-/Fasenradius, Musterabstand und
> andere wurden diskutiert). Prüfe die aktuelle Menge gegen den Build, wenn du diese Seite fertigstellst.
