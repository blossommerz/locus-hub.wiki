<!-- breadcrumb -->
[Start](Home) › Transformieren

‹ Vorherige: [Pfeilstil](node-arrow-style) | Nächste: [Verschieben](node-move) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-transform.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Transformieren-Knoten</h1>

*Die Kategorie Transformieren der Knotenpalette.*

Füge diese über **Transformieren** im Knotenmenü hinzu. Jeder Eintrag verlinkt zu seiner eigenen Seite.

<img src="../images/icons/node-move.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Verschieben](node-move)** — kopiert Geometrie, gestuft entlang eines Von→Bis-Vektors (n Kopien); das Geometrie-Vektor-Gegenstück zu Verschieben XY.

<img src="../images/icons/node-translate-xy.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Verschieben XY](node-translate-xy)** — kopiert Geometrie, gestuft um einen eingegebenen X/Y-Versatz (n Kopien), jede eine eigene Gruppe; das numerische Gegenstück zu Verschieben.

<img src="../images/icons/node-rotate.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Drehen](node-rotate)** — n gedrehte Kopien der Geometrie um einen Zentrumspunkt; oder verdrahte ein Wert-Feld in Winkel, um jedes Element per Bild an Ort und Stelle zu drehen (ein Fluss-/Orientierungsfeld).

<img src="../images/icons/node-scale.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Skalieren](node-scale)** — verändert Geometrie um einen gleichmäßigen Faktor um ein Zentrum (ihren eigenen Schwerpunkt, wenn kein Zentrum verdrahtet ist); verdrahte ein Wert-Feld in Skalieren für bildgesteuerte Halbtöne pro Element.

<img src="../images/icons/node-mirror.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Spiegeln](node-mirror)** — spiegelt Geometrie an einer Achsenlinie durch Achsenanfang → Achsenende; Original behalten behält das Original neben der Spiegelung.

<img src="../images/icons/node-offset.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Versatz](node-offset)** — versetzt Geometrie um einen vorzeichenbehafteten Abstand; Ecke 0 Spitz/1 Rund/2 Fase/3 Keine.

<img src="../images/icons/node-fillet.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Verrundung](node-fillet)** — rundet Ecken mit tangentialen Bögen eines festen Radius ab (Ecken, wo zwei gerade Kanten zusammentreffen; Radius automatisch begrenzt, um in jede Ecke zu passen).

<img src="../images/icons/node-chamfer.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Fase](node-chamfer)** — schrägt Ecken mit geraden Kanten ab (der gerade Vetter der Verrundung); Kanten = Fasensegmente pro Ecke (1 = eine flache Fase, höher = eine facettierte Rundung).

<img src="../images/icons/node-array.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Muster](node-array)** — kopiert Geometrie in ein Anzahl-X × Anzahl-Y-Raster mit Abstand X/Y.

<img src="../images/icons/node-array-directed.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Muster: Gerichtet](node-array-directed)** — Gitteranordnung entlang zweier Basisvektoren; Vektor 1/2 als Segment (a→b) oder Punktspitze + Basispunkt (Spitze − Basis); für gescherte/schiefe/hexagonale Gitter; Entzerren (0/1/2) verhindert das Kippen.

<img src="../images/icons/node-place.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Platzieren](node-place)** — stempelt eine Kopie einer Geometrie auf jeden Punkt in einer Liste; ihr Basispunkt landet auf jedem Punkt (Schwerpunkt, wenn nicht verdrahtet).

<img src="../images/icons/node-placevariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[PlatzierenVariante](node-placevariant)** — stempelt ein Mitglied einer Sammlung auf jeden Ort, gewählt per Index (0-basiert, umlaufend).

<img src="../images/icons/node-rotatevariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[DrehenVariante](node-rotatevariant)** — das rotatorische Gegenstück zu PlatzierenVariante: an jedem Ort stempelt es eine rotatorische Rosette, deren jede Kopie ein unabhängiges Mitglied einer Sammlung ist, um Basis gedreht.

<img src="../images/icons/node-mirrorvariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[SpiegelnVariante](node-mirrorvariant)** — das Reflexions-Gegenstück zu PlatzierenVariante: an jedem Ort ein gespiegeltes Paar, dessen Original und Reflexion jeweils ein unabhängiges Mitglied einer Sammlung sind, über eine Achse (Achse A→Achse B).

<img src="../images/icons/node-rotatemirrorvariant.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[DrehenSpiegelnVariante](node-rotatemirrorvariant)** — das Dieder-Gegenstück: an jedem Ort eine gespiegelte rotatorische Rosette (Kaleidoskop), deren jede Kopie ein unabhängiges Mitglied einer Sammlung ist — jeder Rotationsslot erhält die Kachel UND ihre Reflexion.

<img src="../images/icons/node-polar-warp.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Polarverzerrung](node-polar-warp)** — wickelt den Begrenzungsrahmen-Bereich einer Geometrie auf einen Kreisring (Innen-/Außenradius); ihr X wird Winkel (Kanten treffen sich auf +Y), ihr Y wird Radius.
