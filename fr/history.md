<!-- breadcrumb -->
[Accueil](Home) › Comment Locus est né

‹ Précédent : [Bienvenue](welcome) | Suivant : [Communauté et assistance](community) ›

# Prise en main

<!-- /breadcrumb -->

# Comment Locus est né

*Le chemin parcouru d'une expérience Blender à une application de géométrie native et exacte en courbes.*

Locus est né d'une décision : prendre au sérieux les groupes de symétrie du papier peint comme moteur de conception pour la fabrication. La question ouverte était : avec quoi le construire.

J'ai commencé dans mon logiciel 3D préféré, Blender, avec ses nodes de géométrie. La symétrie fonctionnait — mais dès que je suis passé aux formes courbes, les limites d'un modèle sommet/arête/face sont apparues. Un maillage ne peut jamais qu'approximer une courbe, et même des courbes paramétriques simples n'étaient pas vraiment possibles.

J'ai donc réécrit les systèmes de symétrie dans Rhino et Grasshopper. Cela a résolu l'essentiel de la géométrie, mais l'outil lui-même semblait lent et lourd — puissant, sans jamais vraiment convenir à un travail géométrique propre.

J'ai finalement tout recommencé de zéro, sous la forme d'une application web légère. À mesure qu'elle grandissait, une part croissante avait besoin d'un véritable backend compilé — et c'est là qu'en est Locus aujourd'hui : une application Tauri et Rust qui compile en application native pour Mac ou Windows, avec une géométrie en lignes et arcs exacte de bout en bout.

Le dernier élément est venu en réfléchissant à qui pourrait l'utiliser. Tout le monde ne parle pas anglais — alors plutôt que de m'appuyer sur des mots, j'ai construit l'interface à base d'icônes que Locus a aujourd'hui, où les outils parlent par images.

## Voir aussi

- [Bienvenue dans Locus Studio](welcome) — ce que c'est et comment les deux fenêtres s'articulent.
