<!-- breadcrumb -->
[Home](Home) › Referenzbilder

‹ Zurück: [Hilfslinien](guides) | Weiter: [Das Ebenen-Bedienfeld](layers-panel) ›

# Beschriftung

<!-- /breadcrumb -->

# Referenzbilder

*Lege ein Rasterbild als Hintergrund hinter deine Arbeit, um es nachzuzeichnen oder daran auszurichten.*

Ein Referenzbild ist ein Bild, das du auf der Leinwand platzierst, um darüber zu arbeiten — eine Skizze, ein Foto, ein Scan, ein bestehendes Muster — sodass du es nachzeichnen oder deine Konstruktion daran ausrichten kannst. Es sitzt hinter allem anderen, rein als etwas zum Anschauen. Es ist keine Geometrie: Nichts rastet daran ein, nichts hängt davon ab, und es exportiert nicht.

### Ein Bild platzieren

Benutze Datei ▸ Bild importieren und wähle ein Bild. Es fällt zentriert auf den Ursprung auf die Leinwand, in seiner eigenen Pixelgröße.

Das Bild wird von **zwei Eckpunkten** an seiner unteren linken und unteren rechten Ecke fixiert. Diese zwei Punkte legen fest, wo es sitzt, wie groß es ist und wie es gedreht ist — und sein Seitenverhältnis bleibt gesperrt, sodass es sich nie unproportional streckt. Ziehe eine der Ecken, um das ganze Bild zu verschieben, in der Größe zu ändern oder zu drehen.

### Es anpassen

- **Verschieben / skalieren / drehen:** ziehe die beiden Eckpunkte.
- **Zurückblenden:** wähle das Bild aus und ändere seine Transparenz im Stilstreifen des Ebenen-Bedienfelds. Den Alphawert herunterzudrehen lässt deine Konstruktion klar über einem schwachen Hintergrund lesbar werden — praktisch zum Nachzeichnen.

Das Bild wird in deiner Design-Datei gespeichert, sodass ein Design mit einem Referenzbild in sich geschlossen bleibt und mit ihr wandert.

### Es ist nur eine Referenz

Ein Referenzbild ist ein Hintergrund und nichts weiter:

- Deine Konstruktion heftet sich nie daran an — es gibt nichts auf dem Bild, an dem man einrasten könnte.
- Es sitzt immer ganz unten im Stapel, unter deiner gesamten Geometrie.
- Es wird beim SVG-Export ausgelassen. Was du darüber zeichnest, wird exportiert; der Hintergrund nicht.

### Nicht dasselbe wie ein bildgesteuertes Feld

Ein Bild als Hintergrund abzulegen ist etwas anderes, als ein Bild zu benutzen, um ein Design zu **steuern**. Auf der Seite des Knotengraphen kannst du ein Bild abtasten, sodass seine hellen und dunklen Werte Parameter über den Raum hinweg steuern — zum Beispiel ein Foto in ein Feld aus Punkten zu verwandeln, die mit seiner Helligkeit wachsen und schrumpfen (ein Halbton). Das ist eine lebende, parametrische Nutzung eines Bildes, die echte Geometrie erzeugt, kein passiver Hintergrund.

Wenn du willst, dass das Bild dein Muster formt, statt nur deine Hand zu führen, siehe [die Feld-Pipeline](pipeline).

> [!NOTE]
> Faustregel: Importiere ein Referenzbild, wenn du *nach Augenmaß nachzeichnen oder ausrichten* willst; nutze ein bildgesteuertes Feld, wenn du willst, dass das Bild selbst Geometrie *erzeugt*.
