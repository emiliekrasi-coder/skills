# Co-conception de maquette avec Claude

Statut : étape ajoutée à la demande de l'autrice du skill. Les capacités précises de Claude Design ne sont pas documentées ici : ne pas en promettre au-delà de ce que la personne voit dans son outil.

## Quel outil ?

| Outil | Pour qui | Usage typique |
|---|---|---|
| **Claude Code** | Personnes à l'aise avec un terminal ou un éditeur de code | Prototype HTML cliquable, itérations rapides, lecture de fichiers du projet |
| **Claude Design** | Disponible dans Claude Entreprise | Conception visuelle avec Claude, sans passer par le code |
| **Figma** (repli, toujours possible) | Designers, et toute personne ayant accès à Figma | Maquettes avec la bibliothèque Spark, guidées par le skill |

Demander à la personne lequel elle a. Si plusieurs : proposer Claude Design pour explorer visuellement, Claude Code pour un prototype cliquable à montrer aux devs, Figma pour la maquette finale avec Spark. Si ni Claude Code ni Claude Design : Figma. La personne doit toujours pouvoir produire une maquette.

**Avec Figma** (bibliothèque Spark : lien dans `design-system-lbc.md`) :
1. Partir du brief de l'étape 5 : liste des écrans et états.
2. Pour chaque écran : dire quels composants Spark poser, avec quels tokens, et ce qui est custom.
3. La personne construit, puis montre (capture, lien ou fichier). Le skill relit : états manquants, écarts avec Spark, accessibilité, textes.
4. Si l'outil Figma est connecté à la session : lire le fichier directement plutôt que demander des captures. Ne pas écrire dans un fichier Figma sans accord explicite.
5. Ne pas supposer que la personne sait utiliser la bibliothèque Spark : lui donner le lien et dire où chercher les composants.

Ne pas affirmer que quelqu'un a accès à l'un ou l'autre : lui demander.

## Entrées à préparer (depuis l'étape 5)

- Parcours et liste des écrans avec leurs états.
- Contraintes design system : sources de vérité, composants Spark, tokens (voir `design-system-lbc.md`).
- Textes, motion et son proposés.
- Références de bench (captures, liens).
- Plateforme visée et taille d'écran.

## Boucle de co-conception

1. **Cadrer l'objectif** : que doit prouver la maquette (parcours, ressenti, motion) et à qui sera-t-elle montrée.
2. **Un écran ou un état à la fois** : commencer par le moment le plus important (le pic de delight), pas par le premier écran.
3. **Montrer, puis demander** : "Qu'est-ce qui sonne faux ?" avant d'enchaîner.
4. **Ajuster** : une modification à la fois, pour savoir ce qui a changé.
5. **Vérifier** : états (vide, erreur, succès, non éligible), mouvement réduit, thèmes clair et sombre, texte long.
6. **Documenter** : liste de ce qui est fait avec Spark, de ce qui est custom, des questions pour l'équipe design system.

## Règles

- Demander explicitement avant de produire du code ou un prototype.
- Ne pas inventer de tokens, de composants ni de valeurs. Si un composant Spark manque : le dire, proposer un équivalent, le marquer "custom, à valider".
- Les tokens marqués "nouveau" (rebranding en cours) ne sont pas utilisés en production sans confirmation : prévenir.
- Le prototype est un support de discussion. Il ne remplace ni la maquette finale ni la revue du design system.
- Garder la durée du motion dans les repères de `design-system-lbc.md`, ou le signaler.
- Ne jamais modifier les maquettes existantes de la personne sans demande : proposer des variantes à côté.

## Livrables possibles

- Prototype cliquable (fichier HTML) ou maquette dans Claude Design.
- Liste des écrans et états couverts.
- Liste des écarts avec Spark.
- Brief dev final (étape 5, livrable 7), mis à jour avec ce qui a été validé.
