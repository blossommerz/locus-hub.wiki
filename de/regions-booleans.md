<!-- breadcrumb -->
[Home](Home) › Regionen & Booleans

‹ Zurück: [Duplizieren, Ablösen & Besitz](duplicate-detach) | Weiter: [Aufräumen](cleanup) ›

# Modellieren — Bearbeiten

<!-- /breadcrumb -->

# Regionen & Booleans

*Verwandle Kurven in gefüllte Regionen und kombiniere sie mit exakter Vereinigung, Schnittmenge und Differenz.*

Eine Region ist eine geschlossene, gefüllte Form — der Baustein, den du vereinigst, subtrahierst und versetzt, um ein Muster zu komponieren. Locus hält Regionen exakt: Wenn eine Grenze eine Kurve macht, bleibt sie ein echter Bogen, keine zerhackte Näherung.

## Eine Region bauen

Es gibt drei Wege, eine zu erstellen.

- **Aus Punkten.** Wähle drei oder mehr Punkte, und Locus füllt das Polygon, das sie umschließen. Wenn an einer Ecke zwei oder mehr echte Punkte auf derselben Stelle gestapelt sind, erscheint eine Auswahlliste, damit du wählst, welcher davon diese Ecke ist — dieselbe Unterscheidungsliste, die auch anderswo für einen zusammenfallenden Stapel verwendet wird (siehe [Punkte](points#picking-among-stacked-points)). Ein Klick zurück auf deine erste Ecke schließt die Schleife **nach Position**, nicht danach, welches exakte Punktobjekt du ausgewählt hast, sodass die Region auch dann zuverlässig schließt, wenn ihr Start und Ende zu unterschiedlichen, aber zusammenfallenden Punkten aufgelöst werden.
- **Aus umschließenden Kanten.** Wähle Kurven, die bereits eine Schleife schließen, und verwandle sie in eine gefüllte Region. Wenn die Endpunkte fast berühren, verschweißt Locus sie, damit die Grenze sauber schließt (du bekommst eine kurze Bestätigung, wenn das passiert).
- **Durch Füllen eines umschlossenen Raums.** Greife zu Füllung (der Farbeimer) und klicke in eine Fläche, die Kurven bereits umschließen. Locus verfolgt die umgebenden Kurven, schneidet die Grenze aus ihnen heraus und gibt dir eine echte Region — eine, die sich mit der Geometrie bewegt und aktualisiert, aus der sie geschnitten wurde, und sauber gelöscht wird, wenn du sie entfernst. Füllung funktioniert gegen gerade Segmente, Bögen und Kreise, und auch gegen **unendliche Linien und Strahlen** — ein Dreieck aus drei Linien, oder zwei Segmente und ein Strahl, jedes flutet zu einer sauberen Schleife.

> [!NOTE]
> Füllung braucht einen wirklich umschlossenen Raum. Klicke in offene Fläche, und nichts passiert. Ein Klick genau auf eine Grenzlinie ist mehrdeutig — schiebe stattdessen nach innen in die Region.

> [!CAUTION]
> **Gegen den Build prüfen**
> Füllung kann noch nicht gegen eine Ellipsen- oder elliptische-Bogen-Grenze fluten — nur gerade Kanten, Kreisbögen und Kreise werden als Wände erkannt.

## Vereinigung, Schnittmenge, Differenz

<p align="center"><a href="../images/de/diagrams/regions-booleans.png"><img src="../images/de/diagrams/regions-booleans.png" width="100%" alt="Zwei überlappende Regionen A und B, dann die drei booleschen Ergebnisse — Vereinigung (ihr zusammengeführter Umriss), Schnittmenge (die geteilte Linse) und Differenz (A minus B, eine Sichel) — jedes zeigt die behaltene Fläche gefüllt, mit den beiden Eingängen als gestrichelte Umrisse durchscheinend gezeigt"></a></p>

Die drei booleschen Operationen kombinieren Regionen, und jedes Ergebnis kommt als **exakte Geometrie** zurück — Bögen bleiben Bögen. Das ist Locus' eigene analytische Boolean-Engine, sodass eine Kreis-und-Bogen-Form die Operation übersteht, statt zu einem vieleckigen Polygon zu verkommen.

*Dieselben zwei Regionen unter jeder Operation: **Vereinigung** führt sie zu einer Form zusammen, **Schnittmenge** behält nur die Fläche, die sie teilen, und **Differenz** gibt A minus B zurück. In jedem Ergebnisfeld sind die beiden Eingänge durchscheinend gezeigt, damit du lesen kannst, was behalten wurde.*

- **Vereinigung** verschweißt alles zu einer Region — alle Eingänge zu einer einzigen gefüllten Form zusammengeführt, Löcher inklusive.
- **Schnittmenge** behält nur die Fläche, die zwei Formen teilen.
- **Differenz** subtrahiert — sie gibt die erste Form minus dem Rest zurück.

### Über eine Liste hinweg arbeiten

Schnittmenge und Differenz sind **listenbewusst**, was das Zuschneiden eines ganzen Musters auf eine Form zu einem einzigen Schritt macht.

- Der **A**-Eingang ist das *Subjekt* — wenn er viele separate Regionen enthält, wird jede einzeln bearbeitet, sodass eine Liste von zehn Formen bis zu zehn Formen ausgibt.
- Der **B**-Eingang ist das *Werkzeug* — eine Form, die von jedem Subjekt zuschneidet oder subtrahiert.

Um also ein ganzes Feld von Motiven auf eine Umrandung zu beschneiden, speise das Feld in A und die Umrandung in B mit Schnittmenge. Eine einzelne Region in A verhält sich genau wie ein einfacher Zwei-Formen-Boolean.

> [!TIP]
> Differenz hängt von der Reihenfolge ab — es ist immer die erste Form minus dem Rest. Wenn eine Subtraktion invertiert oder leer herauskommt, tausche, welche Form das Subjekt ist.

## Eine Region versetzen

**Versatz** vergrößert oder verkleinert die Grenze einer Region um einen Abstand, den du festlegst, und behandelt die Ecken als spitz, rund, gefast oder offen gelassen. Ein Versatz von null lässt die Form unverändert durch. Versatz ist, wie du einen Musterumriss in ein schneidbares Band verwandelst, und er passt natürlich zum obigen Boolean-Arbeitsablauf.

Für das Runden und Abschrägen von Ecken siehe die Knoten [Verrundung](node-fillet) und [Fase](node-chamfer).
