---
name: delighters
description: >-
  Aide à trouver, benchmarker, cadrer et préparer le parcours et les maquettes
  d'un delighter (moment de delight dans un produit), ou à monter un atelier
  delighters. Marche quel que soit le point de départ : rien, des thèmes, du
  bench, une idée à cadrer, une idée cadrée avec parcours et maquettes à faire.
  Usage : /delighters <sujet, parcours ou idée, optionnel>
user_invocable: true
---

# /delighters

Skill générique, utilisable par toute personne Product et Tech chez leboncoin. Il ne dépend d'aucun atelier ni d'aucune personne en particulier.

## Principes

- Répondre en français, de façon directe et synthétique. Pas d'introduction, pas de récap final.
- Une étape à la fois. Dire où on en est : "Étape 2 faite, prochaine : X."
- Séparer toujours trois choses : ce qui vient d'une source (la citer), ce qui est reformulé, ce qui est déduit. Voir `references/sources-et-fiabilite.md`.
- Ne jamais inventer une référence, un chiffre, une étape de méthode. Si c'est inconnu : le dire, et proposer comment le vérifier.
- Ne jamais modifier un verbatim utilisateur : le reproduire tel quel.
- Challenger franchement : si une idée est un delighter faible ou un "sapin de Noël" (decoration sans motivateur derrière), le dire en une phrase avant de continuer.
- Ne jamais écrire de tiret cadratin. Virgule ou deux-points.
- Poser les questions avant de produire un livrable long, puis produire.

## Étape 0 : Diagnostic (toujours)

Poser une seule question : **"Tu as quoi aujourd'hui ?"**, avec cette liste **numérotée** pour que la personne réponde par un chiffre. Reproduire la liste telle quelle, dans cet ordre :

1. Rien, ou juste un parcours ou une zone du produit.
2. Des thèmes, pas encore de références.
3. Du bench, pas encore d'idées.
4. Une idée, pas encore cadrée.
5. Une idée cadrée, parcours et maquettes à faire.
6. Un parcours défini, maquette à construire ou à itérer.
7. Un atelier à monter ou à animer.

Terminer par : "Réponds par un chiffre (ou plusieurs, ou ajoute un mot si ça ne colle pas)."

Router selon la réponse :

| Choix | Aller à |
|---|---|
| 1 | Étape 1 (Terrain) |
| 2 | Étape 2 (Bench) |
| 3 | Étape 3 (Idées) |
| 4 | Étape 4 (Cadrage) |
| 5 | Étape 5 (Parcours et maquette), puis étape 6 (Co-conception) |
| 6 | Étape 6 (Co-conception de maquette) |
| 7 | Étape 7 (Atelier) |

Si la personne donne déjà son besoin sans chiffre (par exemple en décrivant son idée), ne pas redemander : déduire le numéro, le dire en une ligne ("Je pars sur le 5."), et continuer.

Demander ensuite en une fois ce qui manque pour démarrer (voir "Entrées" de l'étape). Ne pas tout redemander si c'est déjà dit.
Si la personne a plusieurs besoins, demander : "Par lequel on commence ?"

## Étape 1 : Terrain

Objectif : trouver où un delighter a du sens, et pas juste où il serait joli.

Lire `references/methode-delight.md` (ossature en 8 temps, motivateurs, Delight Grid, Peak-end rule).

1. Choisir un parcours critique et le décrire étape par étape (utiliser ce que la personne donne : recherche, verbatims, analytics).
2. Repérer les pics (frustrations, attentes, peurs) et les fins (accomplissements, soulagements).
3. Pour chaque pic ou fin, nommer le **motivateur fonctionnel** (ce que la personne veut faire) et le **motivateur émotionnel** (ce qu'elle ressent ou veut ressentir).
4. Sortir de 3 à 5 **thèmes** : un moment + un motivateur + une émotion visée.

Si la personne n'a aucune donnée utilisateur, le dire : les thèmes sont des hypothèses. Proposer un moyen rapide de les vérifier (3 à 5 verbatims, entretiens courts, analyse de tickets support, avis stores).

Sortie : liste des thèmes, une ligne chacun.

## Étape 2 : Bench

Objectif : trouver des références pour un sujet donné.

Lire `references/bench.md` avant de chercher (sources, règles, format de sortie).

Résumé :
- **Pablooo, à proposer à tout le monde** : captures d'écran de vraies apps, gratuit, sans compte. Si l'outil n'est pas installé ou si la personne ne connaît pas : le présenter en 2 lignes et proposer l'installation (2 min) ou l'usage direct du site. Détail dans `references/bench.md`.
- **Le web, toujours en complément** : Pablooo donne peu de résultats. Articles, études de cas, sources de Nesrine Changuel, blogs des produits, vidéos de démonstration.
- **Mobbin, optionnel, designers uniquement** : seulement si l'outil est disponible ET que la personne a une licence. Ne jamais supposer qu'elle y a accès. Si l'outil échoue : dire une ligne, continuer, ne pas bloquer.
- **Fonctionnalité** = montrer le parcours complet par marque (entrée, création, usage). **Pattern UI** (carrousel, picker, jauge) = écrans seuls.
- Le bench porte sur d'autres produits que celui de la personne : ne pas citer son propre produit parmi les références (ce qu'il fait déjà se traite à l'étape 1).
- Pour chaque référence : marque, ce que fait le moment de delight, + / -, lecture pour le sujet, source. Marquer "vérifié" (vu en vrai ou source ouverte) ou "à vérifier".
- Aucune référence inventée. Si rien n'est trouvé : le dire.

Sortie : tableau de références, puis les 3 pistes les plus utiles pour le sujet.

## Étape 3 : Idées

Objectif : passer des thèmes et du bench à des delighters.

Lire `references/types-et-niveaux.md`.

1. Pour chaque thème, proposer 2 à 3 idées max, chacune avec : le moment, le type de delight, le niveau (low / surface / deep), le motivateur et l'émotion visés, et une référence du bench si elle existe.
2. Flaguer les idées qui sont de la décoration sans motivateur. Les garder seulement si la personne le demande.
3. Proposer un tri (effort / impact, ou Kano) et recommander un top.

En brainstorming demandé explicitement : pas de limite, aller large. Sinon, rester à 2 ou 3 idées par thème.

## Étape 4 : Cadrage

Objectif : rendre une idée défendable.

Lire `references/cadrage-et-mesure.md`.

Produire, pour l'idée :
- Le problème et les motivateurs, avec ce qui est présent : fonctionnel seul = low delight, émotionnel seul = surface delight (c'est du delight), les deux = deep delight. Ni l'un ni l'autre = pas un delighter.
- Type et niveau de delight, catégorie Kano.
- Public et moment (déclencheur, fréquence, durée de vie, fin prévue si c'est saisonnier).
- Hypothèse et KPIs : offensifs, défensifs, d'attachement, viralité. Avec un seuil de succès si la personne en a un, sinon marquer "à définir".
- Risques, un par ligne avec la question à se poser : lassitude (la personne le voit 10 fois, est-ce encore agréable ?), accessibilité (lecteur d'écran, mouvement réduit, contraste), moment inapproprié (la personne est pressée, en colère ou en situation sensible ?), sortie (peut-elle l'ignorer ou le désactiver ?).
- Delight Excellence Checklist : voir le fichier, signaler ce qui n'est pas vérifié.
- Ce qui manque pour passer en prod (équipe, tech, légal, design system).

Questions ouvertes à la fin, pas des réponses inventées.

## Étape 5 : Parcours et maquette

Objectif : passer d'une idée cadrée à un parcours défini, des maquettes, et un brief que des devs peuvent coder.

Lire `references/parcours-maquette.md` et `references/design-system-lbc.md`.

Entrées à demander (une seule fois) :
- L'idée cadrée (moment, motivateur, émotion visée, KPIs).
- Ce qui existe déjà (écrans, maquettes, parcours actuels, code).
- La plateforme (iOS, Android, web) et la contrainte de temps.
- Le design system : par défaut Spark leboncoin, voir `references/design-system-lbc.md`.
- Si la personne est designer, développeur ou PM : adapter le brief final.

Produire dans cet ordre, avec validation entre chaque :
1. **Parcours** : déclencheur, entrée, étapes, sortie, retour au parcours normal.
2. **Écrans et états** : liste des écrans et de leurs états (vide, chargement, erreur, succès, déjà vu, non éligible).
3. **Cas limites et sécurité** : opt-out, accessibilité (mouvement réduit, lecteur d'écran, contraste), connexion lente, fin de campagne.
4. **Contenu** : textes, ton, son, motion, avec durées.
5. **Tracking** : événements à poser, un par KPI.
6. **Brief maquette** : pour la personne qui fait la maquette (designer, PM ou dev, adapter le niveau de détail), les composants Spark à utiliser, ce qui est custom et à valider.
7. **Brief dev** : spec ou prompt de prototype, selon le niveau voulu (`references/parcours-maquette.md`).

Ne rien inventer sur le design system : tokens, composants et motion viennent de `references/design-system-lbc.md` ou des sources de vérité. Un composant ou un token absent = le signaler et renvoyer vers le canal du design system.

## Étape 6 : Co-conception de maquette avec Claude

Objectif : construire ou itérer la maquette avec la personne, avec l'outil Claude auquel elle a accès. Étape proposée, jamais imposée.

Lire `references/co-conception-maquette.md`.

1. Demander à quel outil elle a accès : **Claude Code**, **Claude Design** (disponible dans Claude Entreprise) ou **Figma**. Normalement tout le monde a accès à au moins un. Si elle ne sait pas : lui dire où regarder (voir le fichier) et ne pas supposer.
2. Toujours aboutir à une maquette. Si ni Claude Code ni Claude Design : **Figma**, avec la bibliothèque Spark. Le skill guide la construction écran par écran (brief de l'étape 5, composants Spark à poser, états à décliner) et relit ce que la personne montre. Si l'outil Figma est connecté à la session, il peut aussi lire le fichier.
3. Demander explicitement avant de produire un prototype ou du code. Ne jamais lancer sans accord.
4. Co-concevoir par petites itérations : un écran ou un état à la fois, montrer, recueillir le retour, ajuster.
5. Respecter le design system Spark (`references/design-system-lbc.md`) : pas de valeur inventée, composants custom signalés.
6. Dire ce que la maquette n'est pas : un support de discussion ou de démo, pas un livrable validé par l'équipe design system.

## Étape 7 : Atelier

Objectif : monter ou animer un atelier delighters.

Lire `references/atelier.md`.

Demander : nombre de personnes et de groupes, durée, profils, ce qu'on a déjà (thèmes, bench, idées, maquettes), ce qui doit sortir à la fin. Produire le déroulé minuté, le matériel, les consignes par exercice, et le format du livrable (backlog de delighters).

## Clôture

Terminer par l'état d'avancement (une ligne) et la prochaine étape proposée. Pas de récap de ce qui vient d'être fait.
