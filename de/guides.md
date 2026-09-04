<!-- breadcrumb -->
[Home](Home) › Hilfslinien

‹ Vorheriges Thema: [Lineale](rulers) | Nächstes Thema: [Referenzbilder](reference-images) ›

# Beschriftung

<!-- /breadcrumb -->

# Hilfslinien

*Ziehe Referenzlinien auf die Zeichenfläche, um deine Konstruktion daran auszurichten und einrasten zu lassen.*

<p align="center"><a href="../images/de/diagrams/rulers-guides-guides.png"><img src="../images/de/diagrams/rulers-guides-guides.png" width="560" alt="Das Modellierfenster mit einer vertikalen und einer horizontalen cyanfarbenen Hilfslinie. Eine Hilfslinie wird gerade mit dem Cursor aus dem oberen Linealband nach unten gezogen; ein ausgefüllter blauer Punkt markiert einen Punkt, der an einer Hilfslinie einrastet, und ein blauer Kreis mit Kreuz markiert eine Kreuzung, an der sich die beiden Hilfslinien treffen."></a></p>

Eine Hilfslinie ist eine gerade Referenzlinie, die du auf der Zeichenfläche platzierst, um Dinge daran auszurichten. Eine horizontale Hilfslinie verläuft in fester Höhe von links nach rechts; eine vertikale Hilfslinie verläuft an fester Position auf und ab. Hilfslinien sind nicht druckende Hilfsmittel — sie werden nicht zu Geometrie, nichts, was du baust, hängt von ihnen ab, und sie bleiben beim SVG-Export außen vor. Sie bleiben aber Teil deiner Datei: Sie werden gespeichert, sind rückgängig machbar, können ausgewählt werden und erscheinen im Ebenen-Bedienfeld wie andere Objekte.

### Eine Hilfslinie erstellen

Schalte zuerst die Lineale ein (Ansicht ▸ Lineale anzeigen) und ziehe dann von einem Lineal nach innen:

- Klicke innerhalb des **oberen** Linealbands und ziehe nach unten, um eine **horizontale** Hilfslinie herauszuziehen.
- Klicke innerhalb des **linken** Linealbands und ziehe nach innen, um eine **vertikale** Hilfslinie herauszuziehen.

Die Hilfslinie folgt deinem Cursor und wird dort abgelegt, wo du loslässt. Lässt du über dem Linealband los, wird sie verworfen. Hilfslinien werden als dünne cyanfarbene Linien über deiner Geometrie gezeichnet, und du kannst sie alle mit Ansicht ▸ Hilfslinien anzeigen ein- oder ausblenden (wird zwischen Sitzungen gemerkt) — oder mit **⌘;**, ohne die Tastatur zu verlassen.

Du musst eine Hilfslinie nicht nach Augenmaß platzieren. Beim Erstellen kannst du **eine exakte Koordinate eingeben**, an der sie landen soll — das X für eine vertikale, das Y für eine horizontale Hilfslinie, in deiner aktuellen Maßeinheit — statt sie vom Lineal zu ziehen und in Position zu rücken. Praktisch, wenn du die gewünschte Position bereits kennst.

### Anpassen und entfernen

- **Neu positionieren:** Wähle eine Hilfslinie aus und ziehe sie an eine neue Stelle.
- **Exakte Position eingeben:** Öffne eine Hilfslinie im Ebenen-Bedienfeld und bearbeite ihre Koordinate direkt — X für eine vertikale, Y für eine horizontale Hilfslinie, in deiner aktuellen Maßeinheit. Da Hilfslinien von Hand platziert werden, ist dieser Wert immer bearbeitbar.
- **Alle sperren:** Drücke **⌘⇧;**, um alle Hilfslinien auf einmal zu sperren (oder alle zu entsperren, falls schon welche gesperrt sind) — eine schnelle Möglichkeit, deine Ausrichtungslinien einzufrieren, damit du beim Arbeiten keine versehentlich verschiebst, und sie später wieder freizugeben. Eine gesperrte Hilfslinie rastet weiterhin ein — sie lässt sich nur nicht ziehen.
- **Löschen:** Entferne sie wie jedes andere Objekt.

### Hilfslinien sperren sich beim Platzieren automatisch

„Gesperrt" ist eine dauerhafte Einstellung, nicht nur ein einmaliger Schalter für die Hilfslinien, die du gerade hast: **⌘⇧;** kehrt auch um, ob *neue* Hilfslinien gesperrt herauskommen. Hast du also einmal deine Hilfslinien gesperrt, um sie einzufrieren, sperrt sich die nächste Hilfslinie, die du von einem Lineal ziehst, in dem Moment selbst, in dem du sie fertig platziert hast — egal, ob du sie nach Augenmaß ablegst oder ihre exakte Koordinate eingibst — statt entsperrt zu landen und darauf zu warten, vom nächsten ⌘⇧; eingesammelt zu werden. Entsperre, und neue Hilfslinien landen wieder frei. So oder so bleibt es derselbe eine Kurzbefehl.

### An Hilfslinien einrasten

Schalte Bearbeiten ▸ An Hilfslinien einrasten ein (es sitzt neben An Punkten einrasten und An Schnittpunkten einrasten), und neue Punkte docken beim Platzieren oder Ziehen an nahen Hilfslinien an — das x zieht zur nächsten vertikalen, das y zur nächsten horizontalen Hilfslinie, jeweils unabhängig. Es funktioniert sowohl beim Platzieren eines Objekts als auch beim Ziehen eines freien Punkts. Punkt- und Schnittpunkt-Einrastungen haben Vorrang vor Hilfslinien-Einrastungen, wenn mehrere in Reichweite sind. Hilfslinien anzeigen muss eingeschaltet sein, damit das Einrasten an Hilfslinien greift, und der Schalter wird bei jeder Sitzung zurückgesetzt.

Du bekommst eine visuelle Bestätigung, wenn eine Einrastung greift:

- Eine einfache Einrastung an einer Hilfslinie zeigt einen ausgefüllten blauen Punkt.
- Eine Einrastung, die auf einer echten **Kreuzung** landet, zeigt eine Kreis-mit-Kreuz-Markierung — dasselbe Zeichen, das für gewöhnliche Schnittpunkte verwendet wird. Eine Kreuzung ist entweder das Zusammentreffen zweier Hilfslinien oder das Kreuzen einer Hilfslinie mit einem Teil deiner Konstruktion.

> [!TIP]
> Da die Linie einer Hilfslinie als unendlich behandelt wird, kannst du dort einrasten, wo sie eine deiner Kurven kreuzt, und einen echten Punkt dort platzieren — eine schnelle Möglichkeit, eine Ausrichtung zu markieren, ohne zusätzliche Konstruktion aufzubauen.

Hilfslinien zählen auch bei der allgemeinen Schnittpunkt-Erkennung, nicht nur bei dieser Vorschau: Klicke mit dem Werkzeug Punkt nahe der Stelle, an der eine Hilfslinie deine Geometrie kreuzt (oder beim Wählen eines Punktes für ein anderes Zeichenwerkzeug), und du landest exakt auf dieser Kreuzung, genau wie beim Klicken auf eine Kreuzung zweier gewöhnlicher Objekte. Eine Hilfslinie kann nicht auf dieselbe Weise ein *Elternteil* sein wie ein echtes Objekt — der Punkt, den sie dir gibt, ist ein einfacher freier Punkt, keiner, der der Hilfslinie folgt —, aber sie ist für den Zweck des präzisen Klick-Landens eine vollwertige Kreuzung.

> [!NOTE]
> Um Hilfslinien herauszuziehen, müssen die Lineale sichtbar sein. Wenn du keine herausziehen kannst, prüfe, ob Ansicht ▸ Lineale anzeigen eingeschaltet ist. Siehe [Lineale](rulers).
