<!-- breadcrumb -->
[Start](Home) › [Kombinieren](nodes-combine) › Aufteilen (Backen)

‹ Vorherige: [Differenz](node-difference) | Nächste: [Aufteilen (Manuell)](node-split-manual) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-split.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-split.png" width="60" alt="Aufteilen-Knotensymbol">&nbsp;&nbsp;&nbsp;Aufteilen (Backen)</h1>

*Überlappende Regionen in eine Gruppe getrennter, unabhängig bearbeitbarer Regionen zerlegen.*

<p align="center"><a href="../images/de/diagrams/node-split-effect.png"><img src="../images/de/diagrams/node-split-effect.png" width="620" alt="Zwei überlappende Kreise links; ein Aufteilen-Pfeil zeigt nach rechts auf dasselbe Paar, jetzt in drei getönte Flächen geschnitten — die linke Mondsichel (1), die Linse, wo sie sich überlappen (2), und die rechte Mondsichel (3), jede als eigene Region umrissen."></a></p>

<p align="center"><a href="../images/de/diagrams/node-split.png"><img src="../images/de/diagrams/node-split.png" width="334" alt="Aufteilen-Knotendiagramm"></a></p>

**Kategorie:** [Kombinieren](nodes-combine) · **Hinzufügen-Menü:** Kombinieren ▸ Aufteilen (Backen)

## Eingänge

- **Regionen** (Region) — eine oder mehrere zu zerlegende Regionen. Wo immer sie sich überlappen, wird die gemeinsame Fläche als eigene Fläche herausgeschnitten.

## Ausgänge

- **Region** (Region) — jede disjunkte Fläche, in die die Eingänge geschnitten werden, zurückgegeben als Gruppe **getrennter, unabhängig bearbeitbarer Regionen**, die du Stück für Stück stylen, behalten oder transformieren kannst.

## Was Aufteilen (Backen) macht

Aufteilen ist der Boolean, der *alles* behält. Wo Vereinigung, Schnittmenge und Differenz jeweils einen Teil der Überlappung wegwerfen, schneidet Aufteilen die Eingänge an jeder Kreuzung und gibt **jedes nicht überlappende Stück** zurück. Zwei überlappende Kreise werden zu drei Flächen — die beiden äußeren Mondsicheln und die Linse dazwischen.

Es gibt eine Gruppe **unabhängiger Regionen** zurück — jede Fläche als eigenes Objekt statt als ein einziges lebendes Boolean-Ergebnis — sodass du die Stücke einzeln stylen, behalten, transformieren oder von Hand bearbeiten kannst. Die Zerlegung läuft im Rust-Boolean-Kernel, sodass Bögen Bögen bleiben — kein Sampling.

Jede Fläche ist ihre eigene Region, sodass die Ausgabe eine Liste ist, auf die du Stück für Stück einwirken kannst: verdrahte sie in einen Behalten-Knoten, um manche Flächen zu verwerfen, oder in [Stil](node-style), um sie unterschiedlich einzufärben. Dieselbe Operation gibt es auf der Zeichenfläche als **Kombinieren ▸ Aufteilen** (siehe [Regionen & Booleans](regions-booleans)).

> [!TIP]
> Eine große Zerlegung — Hunderte überlappender Regionen — ist teuer zu lösen. Greife zu [Aufteilen (Manuell)](node-split-manual), wenn sie nur bei einem Auslöser laufen soll, und parke das Ergebnis zwischen den Impulsen.

## Verwandt

- [Aufteilen (Manuell)](node-split-manual) — dieselbe Zerlegung, nur ausgeführt, wenn ein Auslöser feuert
- [Vereinigung](node-union) · [Schnittmenge](node-intersect) · [Differenz](node-difference) — die Booleans, die einen Teil der Überlappung behalten
- [Regionen & Booleans](regions-booleans) — die Übersicht, und das Aufteilen-Werkzeug im Modellfenster
- [Nach Fläche behalten](node-filter-by-area) — verwirf die winzigen Splitterflächen, die eine Zerlegung hinterlassen kann
