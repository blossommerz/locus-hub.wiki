<!-- breadcrumb -->
[Home](Home) › In Knoten umwandeln

‹ Zurück: [Backen](bake) | Weiter: [Zweifenster-Modus](two-window) ›

# Brücke zwischen Modellieren & Knoten

<!-- /breadcrumb -->

# In Knoten umwandeln

*Verwandle eine handgebaute Konstruktion in einen lebenden, parametrischen Knotengraphen.*

<p align="center"><a href="../images/de/diagrams/convert-before-after.png"><img src="../images/de/diagrams/convert-before-after.png" width="100%" alt="Links, das Modellierfenster: eine handgebaute Konstruktion — Punkte, ein blasser Zirkelkreis und eine hervorgehobene ausgewählte Form. Ein Pfeil mit der Beschriftung In Knoten umwandeln zeigt nach rechts, zum Knotenfenster: zwei Referenz-Knoten (A und B) und ein Schieberegler speisen einen Macro-Cluster, dessen Ausgabe in einen Realisieren-Knoten läuft."></a></p>

Du zeichnest ein Motiv von Hand auf der Modellier-Zeichenfläche — Punkte, Linien, Kreise, eine ganze Konstruktion. **In Knoten umwandeln** nimmt das/die von dir ausgewählte(n) Objekt(e) und baut *sie* als **Knotengraph** neu, den du mit Schiebereglern und Referenzpunkten antreiben kannst. Was auch immer deine Auswahl trägt, das du aber nicht ausgewählt hast — die vorgelagerten Punkte, Linien oder Kurven — bleibt live auf der Zeichenfläche und speist als **Referenz** ein. Die Auswahl ist die Grenze: wähle mehr aus, um mehr umzuwandeln; lass etwas unausgewählt, und es bleibt ein live Eingang. Es ist das parametrische Gegenstück zum Zeichnen von Hand: einmal skizzieren, dann im Knotensystem wiederholen und variieren.

## Was du bekommst

<p align="center"><a href="../images/de/diagrams/convert-anatomy.png"><img src="../images/de/diagrams/convert-anatomy.png" width="100%" alt="Der erzeugte Knotengraph. Links, innerhalb eines gestrichelten Kastens mit der Beschriftung 'Wurzeln, Schieberegler & Schalter — auf der Zeichenfläche behalten, treiben den Graphen an', zwei Referenz-Knoten (A, B), ein Schieberegler und ein Schalter. Sie speisen einen gestapelten Macro-Cluster-Knoten in der Mitte ('die Konstruktion, verpackt') — seine Eingänge umfassen eine Zahl t vom Schieberegler und einen booleschen Wert 'Seite' vom Schalter — dessen Muster-Ausgang in einen Realisieren-Knoten rechts läuft ('ein Realisieren pro ausgewähltem Objekt')."></a></p>

Das Ergebnis kommt in drei Teilen:

- **Wurzelpunkte, Schieberegler und Schalter, außen belassen.** Die freien Punkte, an denen deine Konstruktion hängt, bleiben auf der Zeichenfläche und speisen den Graphen über **Referenz-Knoten** — sodass das Ziehen eines Wurzelpunkts auf der Zeichenfläche den ganzen Graphen live antreibt. Alles andere vorgelagerte, das du nicht ausgewählt hast — eine Linie oder Kurve, auf der die Auswahl aufbaut — wird auf dieselbe Weise referenziert und bleibt live, statt neu gebaut zu werden. Freie Werte, die keine Punkte sind (die Position eines Punktes entlang einer Kurve, eine Teilen-Anzahl, ein Versatzabstand), kommen als **Schieberegler** herein; und die Entweder-Oder-Entscheidungen, die deine Konstruktion getroffen hat — die Führung eines Bogens, welche Seite eine Tangente oder Winkelhalbierende nimmt — kommen als **Schalter** heraus. Beide sitzen außerhalb des Clusters, sodass du sie jederzeit anpassen oder umkippen kannst.
- **Die Konstruktion, verpackt als Cluster.** Alles, was aus diesen Wurzeln abgeleitet ist — die Mittelpunkte, Tangenten, Schnittpunkte, Booleschen Operationen und so weiter — wird als echte Knoten neu gebaut und in einen einzigen Cluster namens **Macro** eingewickelt. Öffne ihn, um die innere Verdrahtung zu sehen oder zu bearbeiten; lass ihn eingeklappt, um den Graphen aufgeräumt zu halten.
- **Ein Realisieren-Knoten pro ausgewähltem Objekt.** Jedes von dir ausgewählte Objekt bekommt seinen eigenen **Realisieren**-Knoten, der es zurück ins Modell materialisiert — eine klare Eins-zu-eins-Zuordnung, jeder einzeln benennbar.

Von links nach rechts gelesen, ist der Graph: **Wurzelpunkte (+ Schieberegler) → der Macro-Cluster → Realisieren**.

## Dein Original bleibt erhalten

Die handgezeichnete Konstruktion wird nicht zerstört. Die von dir umgewandelten Objekte werden **ausgeblendet** — verstaut in einer Gruppe namens **Converted Source**, wiederherstellbar, wann immer du sie brauchst. Alles, was ein live Eingang geblieben ist — die Wurzelpunkte und alles Vorgelagerte, das die Auswahl nur referenziert hat — bleibt auf der Zeichenfläche sichtbar und bearbeitbar, denn das treibt den neuen Graphen an.

## Originalgetreu, nicht nur funktionierend

In Knoten umwandeln reproduziert **dieselbe** Konstruktion, nicht nur eine funktionierende. Es bewahrt die Entscheidungen, die deine Konstruktion getroffen hat — welche Kreuzung ein Schnittpunkt gewählt hat, die Führungsrichtung eines Bogens, welche Seite eine Tangente nimmt —, sodass die neu gebaute Geometrie genau dort landet, wo das Original landete.

Es behandelt die volle Bandbreite an Zeichen- und Konstruktionswerkzeugen — Punkte, Linien, Strahlen, Kreise, Bögen, Ellipsen, Rechtecke und Quadrate, Regionen und Boolesche Operationen, Gleiter, Spiegelungen, Mittelpunkte und Teilungen, Tangenten und Halbierende, sogar Markierstriche und Referenzbilder. Anmerkungen wie Maße und Hilfslinien sind nicht Teil der Geometrie einer Konstruktion, also werden sie einfach an Ort und Stelle belassen; und in dem seltenen Fall, dass etwas Vorgelagertes immer noch nicht neu gebaut werden kann, sagt Locus dir das klar, statt nur einen Teil davon umzuwandeln.

## Hinweise

- Führe es aus der **Befehlspalette** aus — es ist ein Modellierfenster-Befehl.
- Im [Zweifenster-Modus](two-window) **führe zuerst die Fenster zusammen**; In Knoten umwandeln baut in den Knotengraphen hinein und braucht derzeit beide Fenster zusammen.

> **In Knoten umwandeln ersetzt die alte Macro-Funktion.** Wo du früher eine Konstruktions-Makro definiert und abgespielt hast, wandelst du sie jetzt in einen lebenden Knotengraphen um — flexibler, und er schließt direkt an alles an, was das Knotensystem sonst kann.
