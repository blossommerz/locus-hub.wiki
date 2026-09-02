<!-- breadcrumb -->
[Home](Home) › Das Random-Tiler-System

‹ Zurück: [Die Symmetrienotation lesen](symmetry-notation) | Weiter: [Phyllotaxis](phyllotaxis) ›

# Muster & Symmetrie

<!-- /breadcrumb -->

# Das Random-Tiler-System

*Kontrollierter Zufall innerhalb einer Tapetengruppe — streue eine Mischung von Kacheln pro Zelle, während du strikte Symmetrie beibehältst.*

Manchmal willst du nicht in jeder Zelle dasselbe Motiv — du willst Abwechslung. Ein Feld, in dem jede Zelle eine von mehreren Kacheln enthält, gemischt, sodass es lebendig statt mechanisch wirkt, aber trotzdem an eine echte Symmetriegruppe gebunden, sodass es sich wiederholt und als *Muster* liest, nicht als Rauschen. Das ist das Random-Tiler-System, und Designs, die es verwenden, tragen `_rand` im Namen.

Der Trick ist **kontrollierter** Zufall. Die Streuung ist zufällig darin, welche Kachel wo landet, aber die zugrunde liegende Tapetensymmetrie ist strikt — jede Regel der Gruppe gilt weiterhin. Du bekommst Abwechslung und Struktur gleichzeitig.

## Die Bausteine

Die Random-Tiler-Cluster sind aus ein paar kleinen, einfach verständlichen Teilen zusammengesetzt. Du verdrahtest diese selten von Hand — die `_rand`-Cluster erledigen das für dich — aber zu wissen, was jedes davon tut, macht das Ganze vorhersehbar.

### Listenlänge + Zufall

**Listenlänge** zählt, wie viele Kacheln sich in deiner Sammlung befinden. Gib ihr eine Gruppe von sechs Kacheln, und sie meldet sechs.

**Zufall** ist ein gesäter Würfelwurf. Gib ihm einen Bereich und eine Saat, und er erzeugt eine Zahl — aber dieselbe Saat erzeugt immer *dasselbe* Ergebnis, sodass dein Muster reproduzierbar ist. Verdrahte Listenlänge in die obere Grenze von Zufall, und der Würfel würfelt automatisch über genau so viele Kacheln, wie du geliefert hast. Füge eine Kachel hinzu oder entferne eine, und der Bereich passt sich selbst an.

Zufall erzeugt auch eine **Pro-Punkt**-Version: Statt einer Zahl zieht er an jeder Position, nach der gefragt wird, eine unabhängige Ziehung. Das ist es, was es einem einzigen Zufall erlaubt, jeder Zelle im Gitter eine andere Kachel zu geben.

### PlatzierenVariante — eine Kachel pro Standort wählen

**PlatzierenVariante** ist der Knoten, der das eigentliche Streuen erledigt. Er stempelt eine Kopie auf jeden Gitterstandort und wählt an jedem Standort, **welches** Mitglied deiner Sammlung er ablegt, basierend auf einem Index. Verdrahte die Pro-Punkt-Ziehungen von Zufall in diesen Index, und jede Zelle bekommt ihre eigene Kachel — eine echte Mischung, stabil bis du die Saat änderst. Speise stattdessen eine feste Zahl ein, und jede Zelle zeigt dieselbe Kachel, was praktisch ist, um eine Option in der Vorschau zu sehen.

### Zufall pro Punkt — stabile Saat nach Index

Anfangs war die Pro-Punkt-Ziehung an die *Position* jeder Zelle gebunden. Das verursachte eine frustrierende Eigenart: Bewege oder skaliere das ganze Muster, und jede Zelle würfelt neu, was deine sorgfältige Anordnung durcheinanderwirbelt. Die Lösung bindet jede Ziehung an den **Index** der Zelle — ihre Stelle in der Ausgabereihenfolge — statt an ihre Position im Raum. Jetzt bleibt die Mischung stehen, wenn du das Muster transformierst; eine Zelle behält ihre Kachel, während du das Gitter bewegst, skalierst oder drehst.

> [!TIP]
> Wenn sich ein `_rand`-Muster neu mischt, obwohl du die Saat nicht angefasst hast, war das früher das Problem Position-versus-Index. In einem aktuellen Build sollte die Mischung durch Transformationen hindurch stabil bleiben — nur ein Ändern der Saat mischt sie neu.

## Ganze Kacheln intakt halten

Eine Kachel ist oft mehr als eine Form — mehrere Regionen, die zusammen eine Einheit bilden. Die Streuung muss eine Kachel als *Ganzes* bewegen, nicht ihre Teile auseinanderschleudern. Das System macht das mit **einer Ebene der Listenverschachtelung**: einer Sammlung von Kacheln, wobei jede Kachel ihre eigenen mehreren Regionen tragen kann. Listenlänge zählt *Kacheln*, nicht lose Formen, und PlatzierenVariante stempelt eine ganze Kachel — all ihre Regionen zusammen — pro Zelle. Siehe [Listen und Sammlungen](lists-collections) dafür, wie diese Verschachtelung funktioniert.

## Ein `_rand`-Cluster für jede Gruppe

Genau wie jede Tapetengruppe als Cluster-Voreinstellung ausgeliefert wird, hat **jede der 17 Gruppen auch einen `_rand`-Zwilling** — `p1_rand`, `pm_rand`, `pgg_rand`, bis hin zur hexagonalen Familie `p3m1`, `p31m`, `p6` und `p6m`. Jeder Zwilling nutzt die Domäne und Hilfslinien seiner Gruppe exakt weiter und tauscht nur den Muster-Schritt aus: Statt ein Motiv anzuordnen, streut er eine zufällige Kachel pro Zelle. Du legst ihn ab und speist ihm eine **Sammlung** von Kacheln plus eine **Saat** statt eines einzelnen Motivs. Jeder `_rand`-Cluster kommt mit seiner eigenen Beispieldatei, damit du sehen kannst, wie er funktioniert.

## Zufall pro Kopie

Innerhalb einer einzelnen Zelle machen manche Gruppen mehrere Kopien einer Kachel — eine `p6`-Zelle dreht zum Beispiel sechs Kopien um einen Punkt. Standardmäßig zeigt die ganze Rosette aus sechs die *gleiche* zufällig gewählte Kachel. Wenn du lieber möchtest, dass jede der sechs unabhängig gewählt wird — sechs verschiedene Kacheln in einer Rosette — übernehmen das die **Symmetrie-Varianten**-Knoten: Sie stempeln den vollständigen Satz von Drehungen oder Spiegelungen der Gruppe an jedem Standort und ziehen eine frische Zufallsziehung für **jede Kopie**, nicht nur für jede Zelle. Das verschiebt die Abwechslung von pro Zelle auf pro Kopie, für eine reichhaltigere Mischung.

> [!NOTE]
> Aperiodische Kachelungen — Penrose-Kachelungen und ähnliches, die sich nie exakt wiederholen — sind **außerhalb des Umfangs**. Der Random-Tiler bleibt strikt innerhalb der 17 sich wiederholenden Tapetengruppen: Die Anordnung der Kacheln ist variiert, aber das Muster kachelt die Ebene weiterhin periodisch.

## Verwandte Themen

- [Listen und Sammlungen](lists-collections) — die Verschachtelung, die ganze Kacheln intakt hält.
- [Die 17 Tapetengruppen](wallpaper-groups) — die Gruppen, auf denen jeder `_rand`-Zwilling aufbaut.
