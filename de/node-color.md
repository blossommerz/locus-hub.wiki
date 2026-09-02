<!-- breadcrumb -->
[Start](Home) › [Eingabe](nodes-input) › Farbe

‹ Zurück: [Schalter](node-toggle) | Weiter: [Zufall](node-random) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-color.png" width="60" alt="Farbe – Knotensymbol">&nbsp;&nbsp;&nbsp;Farbe (Knoten)</h1>

*Eine RGBA-Farbquelle, die die Farbe als Vektor ausgibt.*

<p align="center"><a href="../images/de/diagrams/node-color.png"><img src="../images/de/diagrams/node-color.png" width="560" alt="Farbe – Knotendiagramm"></a></p>

Der Knoten **Farbe** hält eine Farbe und reicht sie an den Knotengraphen weiter. Seine häufigste Aufgabe ist das Einfärben von Geometrie: verdrahte ihn in den **Füllung**- oder **Kontur**-Eingang eines [Stil](node-style)-Knotens, und die Geometrie, die hindurchfließt — einschließlich dessen, was eine nachgelagerte [Vorschau](nodes-display) im Modellierfenster zeigt — nimmt diese Farbe an.

## Der Farbwähler

Doppelklicke das Farbfeld des Knotens, um den vollständigen Farbwähler zu öffnen. Jede Steuerung ist mit derselben Farbe verknüpft — bewege eine davon, und die übrigen aktualisieren sich passend.

<p align="center"><a href="../images/de/diagrams/color-picker.png"><img src="../images/de/diagrams/color-picker.png" width="380" alt="Der Farbwähler des Farbe-Knotens: ein Farbton-Sättigungs-Rad mit einem Marker, ein vertikaler Helligkeitsregler und ein Live-Vorschaufeld oben; darunter die Zeilen H, S, L, R, G, B und A, jede mit einem Verlaufsregler und einem Zahlenfeld; und unten ein Hex-Feld mit einer Fertig-Schaltfläche."></a></p>

- **Farbton-Sättigungs-Rad** — klicke oder ziehe den Marker, um die Farbe festzulegen. Der **Winkel** um das Rad ist der **Farbton**; der **Abstand vom Zentrum** ist die **Sättigung** (Zentrum = Grau, Rand = voll gesättigt).
- **Helligkeitsregler** (der senkrechte Balken neben dem Rad) — unten dunkel, oben hell. Das Rad malt sich neu, um diesen Helligkeitsausschnitt zu zeigen.
- **Vorschaufeld** — das große Feld rechts zeigt die aktuelle Farbe, einschließlich ihrer Transparenz.
- **H · S · L** — **Farbton** (0–360°), **Sättigung** (0–100 %), **Helligkeit** (0–100 %). Jede hat einen Regler und ein Zahlenfeld zum Eintippen.
- **R · G · B** — die Kanäle **Rot**, **Grün** und **Blau** (0–255) — dieselbe Farbe, ausgedrückt als Bildschirm-Grundfarben.
- **A** — **Alpha**, die Deckkraft von 0 (vollständig transparent) bis 100 % (vollständig deckend).
- **Hex** — der sechsstellige Hex-Code. Lies ihn ab, oder tippe einen ein, um direkt zu einer Farbe zu springen.
- **Fertig** — schließt den Farbwähler; der Knoten behält die Farbe, auf der du ihn belassen hast.

**Kategorie:** Eingabe · **Hinzufügen-Menü:** Eingabe ▸ Farbe

## Ausgänge

- **Farbe** — die gewählte Farbe, als Vektor (RGBA) übertragen, den andere Knoten lesen können.

> [!TIP]
> Ein Farbe-Knoten *hält* nur eine Farbe — der Knoten [Stil](node-style) ist es, der sie auf Geometrie anwendet. Füge einen Stil hinzu, bevor du realisierst, und die Farbe backt sich ins Modell ein.
