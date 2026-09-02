<!-- breadcrumb -->
[Start](Home) › [Transformieren](nodes-transform) › Versatz

‹ Vorherige: [Spiegeln](node-mirror) | Nächste: [Verrundung](node-fillet) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/node-offset.png" width="60" alt="Versatz-Knotensymbol">&nbsp;&nbsp;&nbsp;Versatz (Knoten)</h1>

*Versetzt Geometrie um einen vorzeichenbehafteten Abstand; Ecke 0 Spitz/1 Rund/2 Fase/3 Keine.*

<p align="center"><a href="../images/de/diagrams/node-offset-effect.png"><img src="../images/de/diagrams/node-offset-effect.png" width="470" alt="Versatz-Effekt: ein Fünfeck und sein nach außen versetzter Umriss, mit der Distanz zwischen ihnen in der Mitte der unteren Kante markiert."></a></p>

<p align="center"><a href="../images/de/diagrams/node-offset.png"><img src="../images/de/diagrams/node-offset.png" width="334" alt="Versatz-Knotendiagramm"></a></p>

**Kategorie:** [Transformieren](nodes-transform) · **Hinzufügen-Menü:** Transformieren ▸ Versatz


## Eingänge

- **Geometrie** (beliebig) — die zu vergrößernde(n) oder verkleinernde(n) Form(en).
- **Distanz** (beliebig) — der vorzeichenbehaftete Versatzabstand in **mm** (eine Zahl, ein Wert-Feld oder eine **Liste** — eine pro Element).
- **Ecke** (Aufklappmenü) — wie äußere Ecken gefüllt werden: **Spitz** (Gehrung), **Rund**, **Fase** oder **Keine**. Wähle sie im Aufklappmenü, wenn nicht verdrahtet, oder verdrahte eine Ganzzahl 0–3.

## Ausgänge

- **Geometrie** (beliebig) — die versetzte Geometrie.

## Der Distanz-Eingang — Zahl oder Feld

- **Eine Zahl** — ein Versatzabstand für die gesamte Geometrie.
- **Ein Wert-Feld** — jedes Element wird um den Feldwert an seinem eigenen Schwerpunkt versetzt, sodass unterschiedliche Stellen im Raum unterschiedliche Versätze bekommen (bildgesteuert).

## Siehe auch

- [Bildabtastung](node-image-sample) · [Kurven-Mapper](node-graph-mapper) — Wert-Feld-Quellen für den **Distanz**-Eingang.
- [Feldfähige Knoten](field-nodes) — welche Eingänge ein Feld lesen können · [Die Halbton-Pipeline](pipeline)
