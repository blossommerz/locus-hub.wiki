<!-- breadcrumb -->
[Start](Home) › [Eingabe](nodes-input) › Schieberegler

‹ Vorherige: [Eingabe](nodes-input) | Nächste: [Zahl](node-number) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-slider.png" width="60" alt="Schieberegler-Knotensymbol">&nbsp;&nbsp;&nbsp;Schieberegler (Knoten)</h1>

*Eine per Ziehen einstellbare Zahlenquelle, die du in viele Eingänge zugleich einstecken kannst.*

<p align="center"><a href="../images/de/diagrams/node-slider.png"><img src="../images/de/diagrams/node-slider.png" width="282" alt="Schieberegler-Knotendiagramm"></a></p>

Der **Schieberegler** ist der Arbeitsknoten des Knotengraphen: eine Zahl, die du durch Ziehen einstellst, verdrahtet in so viele nachgelagerte Eingänge, wie du willst. Weil der ganze Knotengraph live ist, aktualisiert das Ziehen am Schieberegler alles, was er speist, in Echtzeit — eine Wiederholungsanzahl, einen Winkel, einen Radius, einen Abstand.

Ein Schieberegler landet immer nur auf Werten in seiner eigenen Reihe — beginnend bei seinem **Min** und in Schritten von **Schritt** hochsteigend (Min, Min + Schritt, Min + 2·Schritt, …) bis zu **Max**. Ob du ihn ziehst, einen Wert eintippst oder ihn im Konfigurationsdialog einstellst — das Ergebnis rastet auf ein echtes Mitglied dieser Reihe ein.

**Kategorie:** Eingabe · **Hinzufügen-Menü:** Eingabe ▸ Schieberegler

## Ausgänge

- **Wert** (Zahl) — der aktuelle Wert des Schiebereglers.

## Konfiguration

Doppelklicke die Zahl des Schiebereglers, um seine Konfiguration zu öffnen und einzustellen:

- **Wert** — der aktuelle Wert (eingerastet auf die Reihe).
- **Min** / **Max** — die Enden des Bereichs.
- **Schritt** — die Schrittweite zwischen erlaubten Werten.

> [!TIP]
> Greife stattdessen zu einem **Zahl**-Knoten, wenn du eine feste Konstante willst, die du selten änderst, und zu einem **Zufall**-Knoten, wenn du einen für dich aus einer Reihe ausgewählten Wert willst. Siehe [Eingabeknoten](nodes-input).
