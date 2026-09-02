<!-- breadcrumb -->
[Start](Home) › [Eingabe](nodes-input) › Zufall

‹ Vorherige: [Farbe](node-color) | Nächste: [Knopf](node-button) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-random.png" width="60" alt="Zufall-Knotensymbol">&nbsp;&nbsp;&nbsp;Zufall (Knoten)</h1>

*Eine gesäte Zufallszahl — der Zufalls-Vetter des Schiebereglers.*

<p align="center"><a href="../images/de/diagrams/node-random.png"><img src="../images/de/diagrams/node-random.png" width="334" alt="Zufall-Knotendiagramm"></a></p>

**Zufall** erzeugt einen Wert aus derselben Art von Reihe, die auch ein [Schieberegler](node-slider) verwendet: er rastet auf **Min + k·Schritt** innerhalb von **[Min, Max]**. Die **Saat** wählt, *welcher* Wert herauskommt — ändere die Saat zum Neuwürfeln — sodass das Ergebnis stabil bleibt, bis sich einer seiner Eingänge ändert, statt bei jeder Neuberechnung zu flackern.

Er hat zwei Ausgänge, und der Unterschied ist der Schlüssel zu Zufallsmustern:

- **Wert** ist eine einzelne Zahl — eine Ziehung für den ganzen Knotengraphen.
- **Pro Punkt** ist ein *räumliches Feld*: eine frische Ziehung an jeder abgetasteten Stelle, eine Auswahl pro Gitterposition. Jede Ziehung ist an den **Index der Stelle** gekoppelt — ihren Platz in der Emissionsreihenfolge des Gitters — nicht an ihre Koordinaten, sodass die Auswahl einer Stelle **an dieser Stelle klebt**, selbst wenn du das ganze Feld bewegst, skalierst oder drehst. So bekommt bei einer `_rand`-Streuung jede Zelle eines Musters ihre eigene Zufallskachel, die eine Transformation übersteht.

**Kategorie:** Eingabe · **Hinzufügen-Menü:** Eingabe ▸ Zufall

## Eingänge

- **Saat** (Zahl) — welcher Wert gezogen wird; ändere sie zum Neuwürfeln.
- **Min** / **Max** (Zahl) — die Enden des Bereichs.
- **Schritt** (Zahl) — die Schrittweite, auf die die Ziehung rastet.

## Ausgänge

- **Wert** (Zahl) — eine Ziehung, überall geteilt, wo sie verdrahtet ist. Rastet auf die Reihe **Min + k·Schritt**; ändere **Saat** zum Neuwürfeln.
- **Pro Punkt** (Feld) — ein *Wert-Feld*, keine einfache Zahl: eine eigene Ziehung an jeder abgetasteten Stelle, jede auf dieselbe Reihe **Min + k·Schritt** gerastet. Da es ein Feld ist, verbindet es sich nur mit **feldfähigen Eingängen** (denen, die pro Stelle abtasten — siehe den Tipp); verdrahte es in einen gewöhnlichen Zahleneingang, und es wird nicht als Zahl gelesen. Jede Ziehung ist an den **Index** ihrer Stelle gekoppelt, sodass das Feld deterministisch ist — dieselbe Stelle erhält immer dieselbe Auswahl, bis sich **Saat**, **Min**, **Max** oder **Schritt** ändert, und die Auswahl folgt der Stelle durch jede Transformation.

> [!TIP]
> Verdrahte **Pro Punkt** in einen feldfähigen Eingang — einen, der einmal pro Stelle abgetastet wird — um jede Kopie unabhängig zu variieren: einen [Platzieren](nodes-transform)/PlatzierenVariante-**Index**, einen [Drehen](nodes-transform)-**Winkel**, einen [Kreis](nodes-primitives)-**Radius**. Verdrahte **Wert** für eine gemeinsame Zufallszahl.

## Siehe auch

- [Bildabtastung](node-image-sample) · [Kurven-Mapper](node-graph-mapper) — die anderen Wege, ein Wert-Feld zu bauen, gesteuert von einem Bild statt einer Zufallsziehung.
- [Feldfähige Knoten](field-nodes) — welche Eingänge ein Feld lesen können · [Die Halbton-Pipeline](pipeline)
