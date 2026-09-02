<!-- breadcrumb -->
[Home](Home) › Glossar

‹ Vorheriges Thema: [Datentyp-Referenz](data-types)

# Referenz

<!-- /breadcrumb -->

# Glossar

*Verständliche Definitionen der wichtigsten Begriffe, die dir überall in Locus begegnen.*

Die Begriffe, denen du auf der Modellier-Zeichenfläche, im Knotengraphen und bei den Muster-Werkzeugen am häufigsten begegnest.

> [!CAUTION]
> **Am Build prüfen**
> Locus entwickelt sich schnell weiter. Einige dieser Begriffe beschreiben Funktionen, die noch verfeinert werden — prüfe das genaue Verhalten anhand der Version, die du gerade verwendest.

## Begriffe

- **Assoziativ** — die Art, wie Geometrie in Locus mit dem verbunden bleibt, was sie definiert. Verschiebst du einen definierenden Punkt, aktualisiert sich alles, was darauf aufbaut, weil die Beziehung gespeichert bleibt, statt fest eingebrannt zu sein.

- **Backen** — live-assoziative Geometrie in einfache, eigenständige Formen verwandeln, die sich nicht mehr aktualisieren, wenn sich ihre Quellen ändern. Nützlich, wenn du ein Ergebnis einfrieren willst.

- **Bridge** — die Verbindung zwischen dem Modellierfenster und dem Knotenfenster. Sie trägt Objekte von der Zeichenfläche in den Knotengraphen und materialisierte Ergebnisse wieder zurück.

- **Cluster** — ein Knoten, der einen ganzen Teilgraphen in einem einzigen Knoten verpackt, gezeichnet als „Stapel von Blättern", damit er auffällt. Eine Möglichkeit, einen Teil eines Knotengraphen aufzuräumen und wiederzuverwenden.

- **Konstruktion** — dein Entwurf als lebendiges Geflecht verwandter Geometrie: die Punkte, Kurven und Regionen auf der Zeichenfläche zusammen mit den Beziehungen, die sie verbinden.

- **Ablösen** — ein Stück Geometrie von dem lösen, was es definiert hat, sodass es unabhängig wird und aufhört, seiner früheren Quelle zu folgen.

- **Feld** — eine Verteilung von Werten oder Richtungen über den Raum, auf die ein Muster reagieren kann.

- **Fundamentalbereich** — die einzelne Kachel eines sich wiederholenden Musters. Kopiere sie nach einer Wallpaper-Gruppe, und die Kopien füllen die Ebene ohne Lücken oder Überlappungen.

- **Gleiter** — ein Punkt, der an einer Kurve fixiert ist, sodass er entlang dieses Trägers gleitet, statt sich frei zu bewegen. Lege einen Punkt auf ein Segment, einen Kreis oder einen Bogen, und er bindet sich daran.

- **Verwaltete Geometrie** — Formen, die die Bridge für dich aus dem Knotengraphen erzeugt. Sie sind auf der Zeichenfläche gesperrt und werden von ihrem Knoten gestylt, nicht von Hand bearbeitet.

- **Knoten** — ein einzelner Baustein im Knotengraphen des Knotenfensters. Jeder Knoten nimmt Eingänge, erledigt eine Aufgabe und gibt Ergebnisse über seine Sockel weiter. Siehe die [Datentyp-Referenz](data-types) für das, was zwischen ihnen fließt.

- **Realisieren** — ein Knotenergebnis in echte Geometrie auf der Modellier-Zeichenfläche materialisieren.

- **Referenz** — ein Live-Zeiger auf ein vorhandenes Objekt, sodass ein Knoten oder ein anderes Objekt es nutzen kann, ohne es zu kopieren.

- **Region** — eine gefüllte, geschlossene Fläche (im Gegensatz zu einer offenen Kurve). Siehe die [Datentyp-Referenz](data-types).

- **Naht** — die Linie, an der zwei Kacheln oder Musterteile aufeinandertreffen.

- **Verschweißen** — Punkte, die übereinanderliegen, zu einem verschmelzen, damit getrennte Teile sauber zusammenfügen. Locus überspringt jede Verschmelzung, die deine Konstruktion zerstören würde.

- **`_rand`** — ein Namenskennzeichen für Muster, die kontrollierten Zufall verwenden. Die Variation ist innerhalb einer Wallpaper-Gruppe begrenzt, sodass das Gesamtergebnis eine strenge, sich wiederholende Symmetrie bleibt.

- **Wallpaper-Gruppe** — eine der 17 mathematischen Arten, wie sich ein Motiv wiederholen kann, um eine flache Ebene zu kacheln. Jedes Muster in Locus lässt sich einer davon zuordnen.
