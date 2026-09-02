<!-- breadcrumb -->
[Start](Home) › [Daten](nodes-data) › Scheitel verschweißen

‹ Vorherige: [Duplikate entfernen](node-dedupe) | Nächste: [Bereinigen](node-cleanup) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<!-- assets pending: ../images/icons/node-weld-vertices.png (icon — Blossom to draw) -->
<h1><img src="../images/icons/node-weld-vertices.png" width="60" alt="Scheitel verschweißen-Knotensymbol">&nbsp;&nbsp;&nbsp;Scheitel verschweißen (Knoten)</h1>

*Zusammenfallende Scheitel innerhalb einer Kontur verschmelzen und die dabei entstehenden Kanten der Länge null entfernen.*

<p align="center"><a href="../images/de/diagrams/node-weld-vertices-effect.png"><img src="../images/de/diagrams/node-weld-vertices-effect.png" width="620" alt="Eine Ecke, an der zwei zusammenfallende Scheitel einen Hauch auseinandersitzen, verbunden durch eine Kante der Länge null; ein Verschweißen-Pfeil zeigt nach rechts auf dieselbe Ecke als einen einzigen sauberen Scheitel."></a></p>

<p align="center"><a href="../images/de/diagrams/node-weld-vertices.png"><img src="../images/de/diagrams/node-weld-vertices.png" width="334" alt="Scheitel verschweißen-Knotendiagramm"></a></p>

**Kategorie:** [Daten](nodes-data) · **Hinzufügen-Menü:** Daten ▸ Scheitel verschweißen

## Eingänge

- **Geometrie** (beliebig) — die zu bereinigende Geometrie.
- **Toleranz** (Zahl, editierbar — Standard 0,02) — wie nah zwei Scheitel in Millimetern beieinanderliegen müssen, um zu einem verschmolzen zu werden.

## Ausgänge

- **Geometrie** (beliebig) — dieselbe Geometrie, bei der die zusammenfallenden Scheitel jeder Kontur verschmolzen und die Kanten der Länge null dazwischen entfernt wurden.

## Wofür Scheitel verschweißen da ist

Dies ist die gezielte Lösung für eine Kontur mit **übereinandergestapelten doppelten Punkten** — dem Defekt, der [Verrundung](node-fillet), [Fase](node-chamfer) oder ein Boolean an einer Ecke scheitern lässt. Es geht jede Kontur durch, verschmilzt zwei Scheitel, die näher beieinander liegen als **Toleranz**, und entfernt die Kanten der Länge null, die diese Verschmelzung hinterlässt.

Es ist der Scheitel-Verschmelzungs-Durchlauf für sich allein. Für eine breitere Bereinigung — Spitzen, Splitter und Konturen unter der Mindestfläche ebenfalls — greife zu [Bereinigen](node-cleanup), das dies als einen seiner Durchläufe einfaltet. Verwende zuerst [Scheitel](node-vertices), wenn du die Duplikate *sehen* willst, bevor du sie verschweißt.

## Verwandt

- [Bereinigen](node-cleanup) — die vollständige Artefakt-Bereinigung; Scheitel verschweißen ist allein sein Scheitel-Verschmelzungs-Durchlauf
- [Duplikate entfernen](node-dedupe) — ganze doppelte *Formen* entfernen, nicht doppelte Scheitel
- [Verrundung](node-fillet) — die Operation, die am häufigsten zuerst eine Verschweißung braucht
- [Scheitel](node-vertices) — eine Kontur auf die zu verschweißenden Duplikate untersuchen
