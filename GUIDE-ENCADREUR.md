# Guide de l'encadreur

Ce document n'est pas destiné aux étudiants. Vous pouvez le supprimer du dépôt avant de leur donner l'accès, ou le garder si cela ne vous gêne pas.

## 1. Préparation du dépôt (avant la séance)

1. Créez dans l'organisation `pfe-info-uhbc-2027` un dépôt **privé** nommé `git-entrainement`.
2. Envoyez-y le contenu de ce dossier (premier commit direct sur `main`, avec votre accès de propriétaire) :
   ```bash
   git clone git@github.com:pfe-info-uhbc-2027/git-entrainement.git
   # copier le contenu du dossier dans le dépôt cloné
   git add .
   git commit -m "Structure initiale du dépôt d'entraînement"
   git push origin main
   ```
   Vérifiez que le dossier caché `.github` a bien été copié et poussé (voir plus haut : `git ls-files .github`).
3. Dans **Settings > Collaborators and teams**, ajoutez les quatre équipes de l'organisation avec le rôle **Write**.
4. Dans **Settings > General > Pull Requests** : autorisez uniquement « Squash merging » et cochez « Automatically delete head branches ».
5. Ne créez pas de règle de protection de `main` ici : le but est de s'entraîner, et les règles viendront sur les vrais dépôts si votre plan le permet. Vous pouvez néanmoins les expliquer comme un rappel.

## 2. Vérifications la veille de la séance

- Les douze étudiants ont **accepté leur invitation** à l'organisation et activé la double authentification.
- Chaque étudiant a Git installé (`git --version`) et peut cloner un dépôt privé. Demandez-leur de tester `git clone` la veille : c'est le point qui échoue le plus souvent.
- Chaque équipe a un éditeur de texte et un terminal ouverts (Git Bash ou PowerShell sous Windows).

## 3. Déroulé conseillé (environ 2 heures)

| Durée | Contenu | Votre rôle |
| --- | --- | --- |
| 10 min | Introduction : à quoi sert Git, vocabulaire (dépôt, commit, branche, `push`, `pull`) | Au tableau, avec un schéma de branches |
| 10 min | Partie 0 et 1 : configuration et clonage | Circulez, résolvez les problèmes d'accès |
| 15 min | Partie 2 : première branche et premier push | Démonstration sur écran, puis les étudiants |
| 20 min | Partie 3 : pull request et relecture | Montrez l'interface GitHub |
| 10 min | Partie 4 : `pull` | Observation |
| 10 min | Partie 5 : annuler | Démonstration rapide |
| 25 min | Partie 6 : conflit | Montrez les marqueurs au tableau avant l'exercice |
| 15 min | Partie 7 : partir de la branche d'un coéquipier | Insistez : c'est le cas de B et C au jalon J1 |
| 10 min | Parties 8 et 9 : secret et `revert` | Démonstration, ou à faire à la maison |
| 5 min | Partie 10 : la routine et la fiche de contrôle | Récapitulatif |

Si le temps manque, gardez les parties 0 à 3, 6 et 7, et laissez les parties 4, 5, 8 et 9 en travail à la maison.

## 4. Conseils d'animation

- Montrez chaque partie **à l'écran** avant de laisser les étudiants la faire : la même commande sur le projecteur et sur l'ordinateur de chacun.
- Faites travailler le trinôme ensemble : un étudiant tape, les deux autres vérifient, puis on tourne.
- Prévoyez des étudiants plus rapides : donnez-leur l'aide-mémoire et demandez-leur d'aider leur voisin.
- Les messages d'erreur sont l'occasion d'apprendre : lisez-les à voix haute avec l'étudiant avant de proposer la solution.

## 5. Les problèmes les plus fréquents

- **Authentification refusée :** pas de connexion par navigateur configurée. Voir DEPANNAGE.md.
- **403 ou « repository not found » :** invitation non acceptée, ou équipe sans accès au dépôt.
- **Éditeur vim après `git commit` sans `-m` :** montrez comment quitter (`:q!`).
- **Un étudiant a poussé sur `main` :** aucune protection n'est active ; revérifiez avec lui l'historique, et utilisez `git revert` pour annuler.
- **Fusion de la pull request de B impossible :** il y a un conflit, c'est précisément la partie 6.

## 6. Validation

Passez voir chaque étudiant avec la fiche de contrôle de la fin d'ATELIER.md. Vérifiez sur GitHub :
- sa fiche dans `participants/` ;
- ses pull requests fusionnées et relues (onglet « Pull requests », filtre « Closed ») ;
- pour A et B : la résolution du conflit dans le dossier de leur équipe.

## 7. Nettoyage après la séance

- Les branches des pull requests fusionnées sont supprimées automatiquement. Supprimez les autres dans l'onglet « Branches ».
- Laissez le dépôt ouvert pendant tout le semestre : les étudiants pourront y revenir pour s'exercer.
- Quand vous n'en avez plus besoin, vous pouvez l'archiver (Settings > Archive this repository).
