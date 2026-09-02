<!-- breadcrumb -->
[Home](Home) › Wie Locus entstand

‹ Vorheriges Thema: [Willkommen](welcome) | Nächstes Thema: [Community & Support](community) ›

# Erste Schritte

<!-- /breadcrumb -->

# Wie Locus entstand

*Der Weg von einem Blender-Experiment zu einer nativen, kurvenexakten Geometrie-App.*

Locus begann mit einer Entscheidung: die Wallpaper-Symmetriegruppen ernsthaft als Grundlage für fertigungsgerechtes Design zu nutzen. Die offene Frage war, womit man das umsetzen sollte.

Ich fing in meinem liebsten 3D-Programm an, Blender, mit seinen Geometrieknoten. Die Symmetrie funktionierte damit — aber sobald ich zu gekrümmten Formen wechselte, zeigten sich die Grenzen eines Vertex/Kante/Fläche-Modells. Ein Mesh kann eine Kurve immer nur annähern, und selbst einfache parametrische Kurven waren kaum möglich.

Also schrieb ich die Symmetriesysteme in Rhino und Grasshopper neu. Das löste den Großteil der Geometrie, aber das Werkzeug selbst fühlte sich langsam und umständlich an — mächtig, aber nie ganz für sauberes geometrisches Arbeiten gemacht.

Schließlich fing ich noch einmal ganz von vorn an, als schlanke Web-App. Mit dem Wachstum brauchte immer mehr davon ein echtes kompiliertes Backend — und da steht Locus heute: eine Tauri- und Rust-Anwendung, die zu einer nativen App für Mac oder Windows kompiliert, mit exakter Linien-und-Bogen-Geometrie durchgehend.

Das letzte Puzzleteil kam aus dem Nachdenken darüber, wer die App nutzen könnte. Nicht jeder spricht Englisch — also baute ich, statt mich auf Wörter zu verlassen, die icon-basierte Oberfläche, die Locus heute hat, bei der die Werkzeuge in Bildern sprechen.

## Siehe auch

- [Willkommen bei Locus Studio](welcome) — was es ist und wie die beiden Fenster zusammenspielen.
