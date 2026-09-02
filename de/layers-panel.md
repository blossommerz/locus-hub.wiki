<!-- breadcrumb -->
[Home](Home) › Das Ebenen-Bedienfeld

‹ Vorheriges Thema: [Referenzbilder](reference-images) | Nächstes Thema: [Datei](menu-file) ›

# Ebenen

<!-- /breadcrumb -->

# Das Ebenen-Bedienfeld

*Die laufende Liste von allem in deiner Konstruktion — durchsuchen, auswählen, gruppieren, stylen, umbenennen, neu anordnen, sperren, ausblenden und neu definieren.*

Das Ebenen-Bedienfeld ist die laufende Liste von allem, was du gezeichnet hast — Punkte, Segmente, Kreise, Bögen, Regionen und die Gruppen, die sie organisieren. Es spiegelt deine Zeichenfläche: Klicke eine Zeile an, um dieses Objekt auf der Zeichenfläche auszuwählen, und klicke ein Objekt auf der Zeichenfläche an, um seine Zeile aufleuchten zu lassen. Die Auswahl fließt in beide Richtungen, sodass das Bedienfeld der Weg ist, um Dinge zu erreichen, die klein, gestapelt oder in einer Gruppe verstaut sind.

Jede Zeile, die andere Dinge enthält, zeigt ein Ausklapp-Chevron — klappe eine Region auf, um ihre Randkanten zu sehen, einen Kreis, um seine definierenden Punkte zu sehen, oder eine Gruppe, um ihren Inhalt zu sehen.

## Eine Zeile lesen

<a href="../images/layers-panel/anatomy.png"><img src="../images/layers-panel/anatomy.png" width="100%" alt="Anatomie des Ebenen-Bedienfelds: ein KNOTEN-Abschnitt, der vorschaubare Knotengraph-Ausgänge auflistet (nur Sichtbarkeits-Schalter — kein Typ, keine Sperre, kein Stil), dann der MODELL-Baum — Gruppe 1 mit dem aufgeklappten Kreis c1, dessen verknüpfte ZENTRUM→A- und RADIUS→B-Definitionspunkte (goldene Rollen-Chips, Winkelpfeil, kursiver verknüpfter Name), die freien Punkte A und B, und eine gesperrte Gruppe 2 mit c2 und Segment 1; eine STIL-Leiste am unteren Rand. Nummerierte Hinweise 1–13 verweisen auf eine Legende, die das Suchfeld, die Abschnittsköpfe KNOTEN und MODELL, Ausklapp-Chevrons, Typ-Icon / Name / Beschriftung, den neu zuweisbaren Rollen-Chip, Sperre, Sichtbarkeit, die Stil-Leiste, die Auswahlspur und die verknüpfte Mitauswahl abdeckt."></a>

Jede Zeile packt viel in eine Zeile. Von links nach rechts: ein **Ausklapp-Chevron** (nur wenn das Objekt aus anderen aufgebaut ist), ein **Typ-Icon**, der **Name** des Objekts, und — weiter rechts — eine **Typ-Beschriftung** in Worten: *Punkt*, *Linie*, *Kreis*, *Senkrechte* und so weiter. Zwischen der Beschriftung und dem rechten Rand sitzen die **Sperr**- und **Auge**-Kontrollen des Objekts. Ein Blick die Liste hinunter sagt dir, was jedes Objekt ist und wie es zu den anderen steht. Frei gesetzte Punkte, die du selbst platziert hast, sitzen auf oberster Ebene unter einem schlichten Namen wie **A** oder **B**.

Klappe ein Objekt auf, und seine Zeilen offenbaren die **Objekte, von denen es abhängt** — seine Quellen — jede mit einem goldenen **Rollen-Chip** markiert, der den Part benennt, den sie spielt. Ein Kreis listet seine **ZENTRUM**- und **RADIUS**-Punkte; eine Linie ihre zwei Punkte; eine Senkrechte ihre **BASIS**-Linie und den Punkt, durch den sie **VERLÄUFT**. Hier verdrahtest du auch eine Definition neu (siehe [Die Quelle eines Objekts neu definieren](#die-quelle-eines-objekts-neu-definieren) unten).

### Verknüpfte Referenzen — der Pfeil und der kursive Name

Wenn eine dieser untergeordneten Zeilen ein **Verweis auf ein Objekt ist, das anderswo** in der Liste lebt — ein Zeiger, keine eigene Kopie — wird sie mit einem kleinen **Winkelpfeil** gezeichnet, und ihr Name steht *kursiv*. Im Bild ist der **RADIUS** des Kreises genau der Punkt **B**, der auch weiter unten auf eigener Ebene sitzt; das kursive **B** unter RADIUS zeigt auf dasselbe Objekt. Ändere das gemeinsam genutzte Objekt einmal, und jede kursive Referenz darauf folgt. Im Gegensatz dazu zeigt die eigene **Heimatzeile** eines Objekts — wo es tatsächlich definiert ist — seinen Namen aufrecht.

### Die Form einer Linie ändern

Ein linienartiges Objekt trägt einen **LINIE**-Chip neben seiner Typ-Beschriftung. Klicke ihn an, um die Form der Linie umzuschalten — zum Beispiel von einer vollen **Linie** zu einem **Strahl** — und zurück. Die Änderung ist live, sodass alles, was auf dieser Linie aufbaut, entsprechend aktualisiert wird.

## Objekte nach Namen finden

Ein Suchfeld sitzt oben im Bedienfeld. Tippe hinein, und die Liste filtert live nach Objekten, deren Name das Eingetippte enthält — Groß-/Kleinschreibung spielt keine Rolle. Treffer werden hervorgehoben, und ihre übergeordneten Gruppen bleiben zur Orientierung sichtbar, sodass du siehst, wo jeder Treffer im Baum sitzt. Vergrabene Treffer tauchen auf, selbst wenn ihre Gruppe eingeklappt war, und der Baum stellt sich wieder her, wenn du die Suche leerst. Eine Zählung zeigt, wie viele Objekte gefunden wurden, und ein ×-Knopf leert das Feld.

> [!TIP]
> Drücke Enter, um alle aktuellen Treffer gleichzeitig auf der Zeichenfläche auszuwählen. Halte ⌘ (oder Strg) und drücke Enter, um die Treffer zu dem hinzuzufügen, was du bereits ausgewählt hast.

### Zeigen, was ausgewählt ist

Es funktioniert auch andersherum: Wähle ein Objekt **auf der Zeichenfläche** aus, und das Ebenen-Bedienfeld scrollt zu seiner Zeile und zeigt sie — klappt dabei jede Gruppe auf, in der es lebt — sodass du von einer Form auf dem Bildschirm direkt zu ihrem Platz im Baum springen kannst.

## Gruppieren

Gruppieren räumt das Bedienfeld auf, ohne Geometrie zu verändern — eine Gruppe ist nur ein Ordner. Wähle die Objekte aus, die du zusammenfassen willst, und drücke ⌘G. Um eine Gruppe wieder aufzulösen, wähle sie aus und drücke ⇧⌘G; ihre Mitglieder fallen zurück an ihren Platz, und nichts geht verloren. Du kannst die Mitgliedschaft auch durch Ziehen von Zeilen umordnen: Lege eine Zeile auf einer Gruppe ab, um sie einzusortieren, oder ziehe sie auf die oberste Ebene heraus, um sie zu entfernen.

### Gruppenvererbung

Gruppen entscheiden auch, wo *neue* Objekte landen. Wenn du etwas innerhalb einer Gruppe auswählst und dann ein Zeichenwerkzeug startest, tritt alles, was du erstellst, derselben Gruppe bei, statt auf oberster Ebene zu erscheinen. Entscheidend ist die Auswahl im Moment, in dem du das Werkzeug wählst — wähle eine Form innerhalb einer Gruppe aus, wähle das Kreiswerkzeug, dann platziere einen Kreis, und der Kreis tritt der Gruppe bei. Wenn die ausgewählten Objekte in verschiedenen Gruppen leben, landet das neue Objekt in der nächstgelegenen Gruppe, die sie alle enthält; teilen sie sich keine Gruppe, bleibt es auf oberster Ebene.

> [!TIP]
> Wenn du ein neues Objekt auf oberster Ebene willst, klicke auf leeren Raum, um deine Auswahl aufzuheben, bevor du das Werkzeug scharf schaltest.

## Elemente anordnen und verschieben

Ziehe eine Zeile, um sie zu verschieben — und wenn du mehrere Zeilen ausgewählt hast, reist die ganze Auswahl gemeinsam. Beim Ziehen zeigen Ablegelinien genau, wo die Elemente landen: vor oder nach einer Zeile, oder innerhalb einer Gruppe. Du kannst Elemente in einen bestimmten Slot innerhalb einer offenen Gruppe ablegen oder sie ganz auf die oberste Ebene herausziehen.

Die Reihenfolge in dieser Liste ist auch die **Zeichenreihenfolge**: Ein Element weiter oben im Stapel malt über die darunterliegenden, sowohl seine Füllung als auch seinen Umriss. Neuanordnen ist, wie du steuerst, was was überdeckt.

## Stylen

Wähle ein oder mehrere Objekte aus und nutze die Stil-Leiste am unteren Rand des Bedienfelds, um ihr Aussehen festzulegen:

- **Füllung** — die Innenfarbe einer geschlossenen Form. Klicke das Farbfeld an, um den Farbwähler zu öffnen (Farbton- und Sättigungsrad, Helligkeit, RGB, HSL, Alpha und Hex — alle verknüpft).
- **Kontur** — die Umrissfarbe. Linien, Strahlen und sogar Punkte können eine Konturfarbe tragen, nicht nur geschlossene Formen.
- **Konturbreite** — die Dicke des Umrisses. Setze sie auf null für gar keinen Umriss.
- **Alpha** — Transparenz, wörtlich angewendet: vollständig deckend am oberen Ende des Bereichs, durchsichtig, je weiter du absenkst.

Ein Gruppenordner kann einen eigenen Stil tragen. Style eine Gruppe, und er prägt sich jedem aktuellen Mitglied auf — und alles, was der Gruppe später beitritt, erbt dieses Aussehen automatisch.

### Gestrichelte Linien

Konturen können gestrichelt sein. Die **Strichelung**-Kontrolle bietet Voreinstellungen — Durchgezogen, Gestrichelt, Gepunktet, Strich-Punkt — plus eine Option Benutzerdefiniert, bei der du eigene Strich- und Lückenlängen in Millimetern festlegst. Zwei Dinge sind zu wissen: Strichlängen sind absolute Millimeter (sie skalieren nicht mit der Konturbreite), und Strichelung ist rein visuell. Sie exportiert sauber nach SVG, beeinflusst aber nie die Geometrie — Schnittpunkte, Füllungen und Einrasten lesen immer die durchgezogene zugrunde liegende Kurve.

> [!NOTE]
> Vom Knotengraphen erzeugte Objekte sind hier schreibgeschützt — die Stil-Leiste zeigt sie so, wie sie von ihrem Knoten gestylt sind. Ändere ihr Aussehen am Knoten, der sie erzeugt hat.

## Umbenennen

Doppelklicke eine Zeile, um sie umzubenennen. Wenn dieses Objekt anderswo referenziert wird — etwa von einem Knoten, der darauf zurückzeigt — aktualisiert sich der Name dort ebenfalls.

## Ausblenden und Sichtbarkeit

Jede Zeile hat eine Auge-Kontrolle, um das Objekt aus- oder einzublenden. Du kannst die aktuelle Auswahl auch vom Bearbeiten-Menü aus oder mit ⌘3 ausblenden; hole ausgeblendete Objekte über das Auge im Bedienfeld zurück.

Eine Gruppe auszublenden blendet alles darin auf der Zeichenfläche aus — ohne jedoch die eigene Ein-/Ausblenden-Einstellung jedes Mitglieds zu ändern. Blendest du die Gruppe also wieder ein, kommt genau das zurück, was vorher sichtbar war, einschließlich jedes einzelnen Elements, das du vorher separat ausgeblendet hattest. Ist ein Mitglied auf sichtbar gesetzt, aber seine Gruppe ausgeblendet, erscheint sein Auge gedämpft — eine Erinnerung, dass ein ausgeblendetes übergeordnetes Element es gerade unterdrückt.

## Objekte sperren

Jedes Objekt hat ein Vorhängeschloss, direkt links neben seinem Auge. Klicke es an, um das Objekt zu sperren: Ein gesperrtes Objekt kann nicht verschoben, mit den Pfeiltasten angestupst, bearbeitet oder gelöscht werden. Es rückt auch auf der Zeichenfläche außer Reichweite — Anklicken, Ziehen eines Auswahlrahmens darüber und Alles auswählen überspringen alle ein gesperrtes Objekt, sodass es nie versehentlich in eine Bearbeitung hineingerät. Ein offener Bügel bedeutet entsperrt; ein geschlossener Bügel bedeutet gesperrt. Sperren ist praktisch für einen Hintergrundrahmen oder eine Referenzform, gegen die du bauen willst, ohne sie versehentlich zu verschieben. Hast du mehrere Objekte ausgewählt, sperrt oder entsperrt das Klicken eines Vorhängeschlosses die ganze Auswahl.

Weil ein gesperrtes Objekt auf der Zeichenfläche nicht angeklickt werden kann, ist sein Vorhängeschloss hier im Ebenen-Bedienfeld der Weg zurück — klicke den geschlossenen Bügel in seiner Zeile an, um es zu entsperren. Hast du etwas gesperrt und die Möglichkeit verloren, es auf dem Bildschirm zu fassen, finde seine Zeile und schalte die Sperre aus.

> [!NOTE]
> Objekte, die dem Knotengraphen gehören, haben kein Vorhängeschloss — der Knotengraph kontrolliert sie.

## Gruppen auf- und zuklappen

Jede Zeile, die andere Dinge enthält — eine Gruppe, eine Region, ein Boolesches Ergebnis — zeigt ein Ausklapp-Chevron. Es zeigt nach rechts, wenn die Zeile eingeklappt ist, und dreht sich nach unten, wenn sie offen ist. Klicke das Chevron an, um diese eine Ebene zu öffnen oder zu schließen. Um eine Gruppe und alles darin Verschachtelte in einem Zug zu öffnen, halte Option, während du klickst.

## Die Quelle eines Objekts neu definieren

Manche Objekte können ändern, wie sie definiert sind. Klappe ein Objekt auf, und du siehst seine definierenden Referenzen — Start- und Endpunkt eines Segments, Zentrums- und Radiuspunkt eines Kreises, die zwei Quellobjekte eines Schnittpunkts. Doppelklicke eine dieser Referenz-Zeilen, dann klicke einen anderen Punkt oder ein anderes Objekt an, und die Definition wechselt zur neuen Quelle. Die Geometrie und alles, was darauf aufbaut, aktualisiert sich sofort, in einem einzigen Rückgängig-Schritt.

Einige Objekte sind „duale Formen" — sie lassen sich auf mehr als eine Weise definieren und zwischen ihnen umschalten. Deshalb bleibt eine Form live: Ändere, worauf sie zeigt, und sie folgt.

> [!CAUTION]
> **Am Build prüfen**
> Welche Referenzzeilen bearbeitbar sind, hängt vom Objekt und davon ab, wie es erstellt wurde. Objekte, die dem Knotengraphen gehören, zeigen hier keine bearbeitbaren Referenzen.
