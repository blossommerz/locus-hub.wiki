<!-- breadcrumb -->
[Start](Home) › Bild & Felder

‹ Vorherige: [Polarverzerrung](node-polar-warp) | Nächste: [Bild](node-image) ›

# Knotenbibliothek

<!-- /breadcrumb -->

<h1><img src="../images/icons/nodes-image-fields.png" width="60" alt="">&nbsp;&nbsp;&nbsp;Bild & Felder-Knoten</h1>

*Die Kategorie Bild & Felder der Knotenpalette.*

<p align="center"><a href="../images/de/diagrams/image-fields-chain.png"><img src="../images/de/diagrams/image-fields-chain.png" width="100%" alt="Die drei Bild-und-Felder-Knoten der Reihe nach verdrahtet: ein Bild-Knoten mit einem Verlaufs-Thumbnail speist Bildabtastung, dessen Feld-Ausgang den Eingang von Kurven-Mapper speist; Kurven-Mapper bildet ihn mit Ausgang Min, Ausgang Max und Vorschau neu ab"></a></p>

Füge diese über **Bild & Felder** im Knotenmenü hinzu. Jeder Eintrag verlinkt zu seiner eigenen Seite.

*Die drei Knoten der Reihe nach: **Bild** hält das Bild, **Bildabtastung** verwandelt es in ein Werte-**Feld**, und **Kurven-Mapper** bildet dieses Feld neu ab. Der Feld-Ausgang steuert dann jeden feldfähigen Knoten nachgelagert.*

<img src="../images/icons/node-image.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bild](node-image)** — ein Referenzbild, fixiert durch zwei Punkteingänge (unten links / unten rechts) mit einem Alpha; doppelklicke den Knoten, um ein Bild zu laden, dann verdrahte ihn mit Realisieren.

<img src="../images/icons/node-image-sample.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Bildabtastung](node-image-sample)** — verwandelt ein Bild in ein FELD von Werten (Helligkeit/R/G/B/Alpha), um andere Knoten zu steuern; klicke die Pillen, um Kanal und Umbruch (Kacheln/Spiegeln/Strecken) einzustellen.

<img src="../images/icons/node-graph-mapper.png" width="44" align="middle" alt="">&nbsp;&nbsp;**[Kurven-Mapper](node-graph-mapper)** — bildet einen Wert (oder ein Feld) durch eine editierbare Kurve im Photoshop-Kurven-Stil um; ziehe Punkte am Knoten, skaliere in Ausgang Min/Max.
