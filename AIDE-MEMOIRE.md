# Aide-mémoire Git

## Avant de commencer (une seule fois par ordinateur)

```bash
git config --global user.name "Prénom Nom"
git config --global user.email "votre-adresse@exemple.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
```

## Voir où on en est

| Commande | À quoi elle sert |
| --- | --- |
| `git status` | Fichiers modifiés, ajoutés, non suivis ; branche actuelle |
| `git log --oneline` | Liste des derniers commits |
| `git log --oneline --graph --all` | Les commits en arbre, avec toutes les branches |
| `git branch` | Branches locales (celle avec `*` est la branche actuelle) |
| `git branch -a` | Branches locales et distantes |
| `git diff` | Modifications pas encore ajoutées |
| `git diff --staged` | Modifications déjà ajoutées, prêtes pour le commit |
| `git remote -v` | Adresse du dépôt distant (GitHub) |

## Travailler avec les branches

| Commande | À quoi elle sert |
| --- | --- |
| `git switch main` | Aller sur la branche `main` |
| `git switch -c ma-branche` | Créer une branche et s'y placer |
| `git switch ma-branche` | Changer de branche |
| `git switch -c ma-branche origin/autre-branche` | Créer ma branche à partir de la branche d'un coéquipier |
| `git branch -D ma-branche` | Supprimer une branche locale (après la fusion de la pull request) |

## Enregistrer son travail

```bash
git add fichier.md            # ajouter un fichier
git add .                     # ajouter tout ce qui a changé (à vérifier avec git status)
git commit -m "Message clair à l'impératif"
```

## Échanger avec GitHub

| Commande | À quoi elle sert |
| --- | --- |
| `git push -u origin ma-branche` | Envoyer une nouvelle branche (la première fois) |
| `git push` | Envoyer les commits suivants de la branche actuelle |
| `git pull` | Récupérer et fusionner les changements de la branche actuelle |
| `git fetch` | Récupérer les nouveautés de GitHub sans rien fusionner |
| `git fetch --prune` | Idem, et supprimer les références aux branches effacées sur GitHub |
| `git merge origin/main` | Fusionner `main` de GitHub dans la branche actuelle |

## Annuler sans danger

| Situation | Commande |
| --- | --- |
| Abandonner les changements d'un fichier non ajouté | `git restore fichier.md` |
| Retirer un fichier de ce qui va être commité | `git restore --staged fichier.md` |
| Annuler le dernier commit **non poussé**, en gardant les fichiers | `git reset --soft HEAD~1` |
| Annuler un commit **déjà poussé** | `git revert identifiant-du-commit`, puis `git push` |
| Mettre de côté son travail en cours | `git stash`, puis `git stash pop` pour le récupérer |

**Interdit : `git push --force`.** Cette commande réécrit l'historique de GitHub et peut effacer le travail des autres.

## La routine de tous les jours

```bash
git switch main
git pull
git switch -c role/sujet-court        # une branche par tâche
# ... travailler, tester ...
git status
git add .
git commit -m "Ajoute l'écran de connexion"
git push -u origin role/sujet-court
# puis ouvrir la pull request sur GitHub, la faire relire, la fusionner
git switch main
git pull
```
