<!-- breadcrumb -->
[Start](Home) › Eingabe

‹ Vorherige: [Übersicht](node-library) | Nächste: [Schieberegler](node-slider) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-input.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Eingabe-Knoten</h1>

*Die Kategorie Eingabe der Knotenpalette.*

<p align="center"><a href="../images/de/diagrams/nodes-input-family.png"><img src="../images/de/diagrams/nodes-input-family.png" width="100%" alt="Ein Knotengraph. Links drei übereinander gestapelte Quellknoten: ein Schieberegler namens Radius (Griff bei 60) mit einem Zahlenausgang, ein eingeschalteter Schalter (wahr) mit einem booleschen Ausgang und ein Knopf mit einer Druck-Steuerung und einem Auslöser-Ausgang. Das Zahlenkabel des Schiebereglers speist den Radius-Eingang eines Kreis: Zentrum Radius-Knotens; der Region-Ausgang des Kreises speist Drehens Geometrie; das boolesche Kabel des Schalters speist Drehens Original-behalten-Eingang; der Ausgang von Drehen speist eine Vorschau und eine Kreuzungszählung; das Auslöser-Kabel des Knopfs speist den Berechnen-Eingang der Kreuzungszählung."></a></p>

*Eingabeknoten sind dort, wo Werte in einen Knotengraphen eintreten. Jeder erzeugt eine Art von Wert — ein Schieberegler oder eine Zahl gibt eine **Zahl**, ein Schalter gibt ein **Wahr/Falsch**, ein Knopf gibt einen **Auslöser** —, den du in einen passenden Eingang nachgelagert verdrahtest. Oben: ein Schieberegler steuert den Radius eines Kreises, ein Schalter kippt Drehens Original behalten, und ein Knopf löst Berechnen von Kreuzungszählung aus.*

Füge diese über **Eingabe** im Knotenmenü hinzu. Jeder Eintrag verlinkt zu seiner eigenen Seite.

<img src="../images/icons/node-slider.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Schieberegler](node-slider)** — eine Zahlenquelle, die du in viele Eingänge einstecken kannst.

<img src="../images/icons/node-number.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Zahl](node-number)** — eine Zahlenkonstante; klicke ihren Wert an, um einen neuen einzugeben.

<img src="../images/icons/node-text.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Text](node-text)** — eine Textzeichenketten-Quelle; doppelklicke zum Tippen. Speist Zeichenketten-Eingänge wie das Muster von Nach Muster behalten.

<img src="../images/icons/node-toggle.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Schalter](node-toggle)** — eine Wahr/Falsch-Quelle; verdrahte ihn in einen booleschen Eingang wie Original behalten.

<img src="../images/icons/node-color.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Farbe](node-color)** — eine RGBA-Farbquelle; gibt die Farbe als Vektor aus.

<img src="../images/icons/node-random.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Zufall](node-random)** — eine gesäte Zufallszahl, der Zufalls-Vetter des Schiebereglers.

<img src="../images/icons/node-button.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Knopf](node-button)** — sendet einen Impuls, wenn gedrückt; verdrahte ihn in einen Auslöser-Eingang, um diesen Knoten auszuführen.
