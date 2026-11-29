# Website_Tools_perso
Des outils simples mais utiles pour ma vie perso

## Publier la bibliothèque de jeux sur GitHub

Dans « Ajouter une catégorie », saisis son nom et choisis si ses jeux sont
principaux, indés ou terminés. Les catégories terminées sont exclues du tirage ;
« Déplacer vers Terminé » utilise la première catégorie terminée.

Après avoir ajouté, supprimé ou déplacé des jeux dans « Tirage Aléatoire », ouvre
« Publier ou importer sur GitHub » et clique sur « Publier la bibliothèque
actuelle ». Les modifications locales ne sont pas publiées automatiquement.
Tu peux aussi choisir un fichier au même format que l'export JSON et utiliser
« Remplacer sur GitHub » pour publier ce fichier. Le dépôt
`theo2b90/Website_Tools_perso` et la branche `main` sont préremplis et peuvent
être modifiés. Le fichier `games.json` doit se trouver à la racine de la branche.

Il faut un jeton personnel GitHub ayant accès à ce dépôt et l'autorisation
**Contents : Read and write**. Le jeton est envoyé à l'API GitHub. Pour le
réutiliser, coche « Mémoriser le jeton » : après une publication réussie, il sera conservé
dans le stockage local du profil de navigateur utilisé, jusqu'à sa suppression.
Il est accessible aux scripts du site et aux personnes ou extensions ayant accès
à ce profil. Le bouton « Oublier le jeton » le supprime de ce navigateur ; il ne
révoque pas le jeton sur GitHub. Ne le partage pas et ne l'ajoute pas au dépôt.
La publication demande une confirmation avant de créer un commit qui remplace le
fichier sur GitHub, y compris les éventuels changements intervenus depuis le
chargement de la bibliothèque. Les règles de protection de branche peuvent
empêcher cette opération.

Pour que GitHub Pages publie le changement, indique la branche source du site ;
le déploiement peut prendre quelques minutes. Une bibliothèque déjà sauvegardée
dans un autre navigateur reste prioritaire : utilise « Recharger depuis fichier »
sur ce navigateur après le déploiement pour récupérer la nouvelle version.

## Publier la collection de parfums

La page « Ma Collection de Parfums » utilise `parfums_fragrantica.json` pour la
collection partagée. Publie d'abord ce fichier et la page HTML sur GitHub ; le
fichier initial est vide et ne remplace pas les parfums déjà enregistrés dans
ton navigateur.

Après avoir ajouté ou supprimé des parfums, ouvre « Publier ou importer sur
GitHub » et clique sur « Publier la collection actuelle ». Tu peux également
publier un export JSON avec « Importer et remplacer sur GitHub ». La publication
remplace le fichier GitHub après confirmation et peut écraser des modifications
faites ailleurs. Le déploiement GitHub Pages peut prendre quelques minutes.

Le jeton mémorisé est partagé avec la page de jeux sur le même site et dans le
même profil de navigateur. « Oublier le jeton » le retire donc pour les deux
pages. Il reste accessible aux scripts du site et aux personnes ou extensions
ayant accès à ce profil ; ne l'ajoute jamais au dépôt.

Une collection locale existante reste prioritaire. Sur un autre navigateur,
utilise « Recharger depuis le fichier » après le déploiement pour la remplacer
par la collection publiée. « Importer JSON » reste un import local : il ne
publie rien tant que tu ne cliques pas sur le bouton de publication GitHub.
