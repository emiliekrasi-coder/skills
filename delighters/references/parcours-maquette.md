# Parcours, maquette et brief dev

Objectif : passer d'une idée cadrée à des livrables que designers et devs peuvent utiliser sans attendre.

## Entrées minimales

- Idée cadrée : moment, motivateur fonctionnel et émotionnel, type et niveau, KPIs.
- Plateforme(s) : iOS, Android, web.
- Existant : écrans actuels, maquettes en cours, code.
- Design system : Spark par défaut (voir `design-system-lbc.md`).
- Profil de la personne : designer, développeur, PM.

## Livrable 1 : parcours

| Champ | Contenu |
|---|---|
| Déclencheur | Qu'est-ce qui lance le delighter (action, date, seuil, événement) ? |
| Éligibilité | Qui le voit, qui ne le voit pas ? Une seule fois ou récurrent ? |
| Entrée | Où la personne arrive dans le delighter ? |
| Étapes | Étape par étape : ce que la personne voit, fait, ressent. |
| Sortie | Comment elle en sort ? Retour au parcours normal. |
| Fin de vie | Durée de la campagne, retrait, fin prévue. |

Format : une liste numérotée, une ligne par étape. Un schéma texte (A, puis B, puis C) suffit. Les maquettes sont faites par la personne, ne pas inventer des écrans sans les lui proposer.

## Livrable 2 : écrans et états

Pour chaque écran : nom, objectif, composants Spark, et états à prévoir :
- défaut
- chargement
- vide
- erreur ou échec
- succès
- déjà vu ou répété
- non éligible
- hors ligne ou connexion lente

## Livrable 3 : cas limites et sécurité

- Opt-out ou fermeture facile.
- Accessibilité : mouvement réduit, lecteur d'écran, contraste, taille de texte, pas d'information portée uniquement par l'animation ou le son.
- Son : désactivé par défaut ou respectueux du mode silencieux.
- Thèmes : clair, sombre, contraste renforcé.
- Moment inapproprié : litige, échec, conflit, argent. Ne pas déclencher de célébration sur un moment négatif.
- Performance : poids des assets, démarrage de l'app.
- Légal et marque : partenariats, droits d'image, mentions.

## Livrable 4 : contenu

- Textes (titres, corps, boutons), dans la langue et le ton de la marque. Proposer 2 variantes max.
- Motion : durées et courbes choisies dans `design-system-lbc.md`. Si hors repères, le dire.
- Son : type, durée, volume, déclencheur.

## Livrable 5 : tracking

Un événement par KPI défini à l'étape de cadrage : vu, ouvert, complété, partagé, fermé, opt-out. Nommer les événements, les propriétés utiles (version, variante) et la fenêtre d'observation.

## Livrable 6 : brief maquette (designer)

- Contexte en 3 lignes : moment, motivateur, émotion visée.
- Parcours et liste des écrans avec leurs états.
- Composants Spark utilisés, et ce qui est custom (à valider avec l'équipe design system).
- Tokens à utiliser (couleurs, typo, espacements, rayons, ombres), pris dans les sources de vérité.
- Motion et son.
- Cas limites et accessibilité.
- Liens utiles : bench, références.

## Livrable 7 : brief dev

Selon le niveau demandé :

**Spec courte** : contexte, déclencheur et éligibilité, parcours étape par étape, états, tracking, critères d'acceptation, ce qui reste hors périmètre.

**Prompt de prototype (vibecoding)** : pour un prototype jetable de démonstration, pas du code de production :
- Objectif : montrer le parcours, pas livrer la fonctionnalité.
- Plateforme et technologie (web mobile par défaut pour un prototype rapide).
- Parcours et écrans, un par un.
- Données factices à utiliser.
- Contraintes design system : composants et tokens listés, pas de valeur inventée.
- Motion et son avec durées.
- Critères pour considérer le prototype "assez bon".
- Rappel : le prototype ne remplace ni la maquette finale ni la revue du design system.

Avant de produire du code, demander explicitement si la personne le veut. Le skill produit des briefs, pas du code, sauf demande claire.

## Critères d'acceptation (modèle)

- Le delighter se déclenche uniquement dans les conditions définies.
- Le parcours normal n'est pas ralenti.
- Les états d'erreur et de non-éligibilité sont gérés.
- Le mouvement réduit est respecté.
- Les événements de tracking arrivent avec les bonnes propriétés.
- Le delighter peut être retiré sans déploiement lourd (flag, campagne).
