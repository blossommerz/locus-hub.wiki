<!-- breadcrumb -->
[Accueil](Home) › Le fichier .locus

‹ Précédent : [Nœuds sensibles aux champs](field-nodes) | Suivant : [Enregistrer et ouvrir](save-open) ›

# Enregistrement, export et fichiers

<!-- /breadcrumb -->

# Le fichier .locus

*Ce que Locus Studio stocke dans un design enregistré, et pourquoi il se rouvre exactement comme vous l'avez laissé.*

Un design Locus s'enregistre dans un seul fichier autonome. Un fichier contient tout ce qui concerne le design — rien ne vit dans un fichier annexe ou une bibliothèque séparée que vous devez garder à côté.

## Ce qu'il contient

Un fichier `.locus` stocke trois choses ensemble :

- **Votre construction** — chaque point, ligne, cercle, arc, région et booléen que vous avez dessiné, exactement comme placé.
- **Votre graphe de nœuds** — le côté générateur du design : les nœuds et les fils entre eux.
- **Le pont entre les deux** — les liens qui enregistrent quelle sortie de nœud a produit quel morceau de géométrie sur le dessin.

Comme les trois voyagent ensemble, un design enregistré est complet à lui seul. Vous pouvez le déplacer, le sauvegarder ou le remettre à une autre machine, et il se rouvre comme un seul document intact.

## Réévaluation à l'ouverture

Tout ce que vos nœuds génèrent est recalculé quand vous ouvrez le fichier. Le résultat stocké est ce que vous voyez immédiatement, mais le graphe de nœuds se réévalue pour que le design redevienne vivant dès qu'il se charge — prêt à ajuster, pas figé.

C'est pourquoi un motif généré revient correct même après des modifications ailleurs dans le graphe de nœuds : le fichier se souvient de la recette, pas seulement de l'image.

## L'extension de fichier

Les nouveaux designs s'enregistrent avec l'extension **`.locus`**.

Les anciens designs enregistrés en **`.locus.json`** s'ouvrent toujours normalement — vous n'avez pas besoin de les convertir. Quand vous enregistrez à nouveau un tel fichier, gardez le nom que vous préférez ; les deux sont reconnus.

> [!TIP]
> Traitez le fichier `.locus` comme le maître. Les exports comme SVG ou DXF sont des instantanés à sens unique et aplatis pour la sortie — ils ne remportent pas votre construction ou votre graphe de nœuds. Gardez le `.locus` si vous voudrez modifier le design plus tard. Voir [Export SVG](export-svg) et [Export DXF](export-dxf).

## Voir aussi

- [Enregistrer et ouvrir](save-open)
- [Gestion des versions](versioning)
