# Atelier Git : de zéro à la pull request

Durée : environ 2 heures. Vous travaillez en équipe de trois : l'étudiant **A** (backend), l'étudiant **B** (web) et l'étudiant **C** (mobile). Chaque partie a un objectif, des commandes, un travail à faire et une vérification. Ne passez à la partie suivante que quand la vérification est bonne.

Gardez [AIDE-MEMOIRE.md](AIDE-MEMOIRE.md) ouvert, et regardez [DEPANNAGE.md](DEPANNAGE.md) si une commande échoue.

Dans tout l'atelier, remplacez `prenom` par votre prénom en minuscules, sans accent, et `equipe` par le nom du dossier de votre équipe dans `equipes/` (`guide-touristique`, `signalement-urbain`, `suivi-patients` ou `resultats-analyses`).

## Partie 0 : préparer son ordinateur (10 minutes)

**Objectif :** que Git sache qui vous êtes, et que vous puissiez parler à GitHub.

```bash
git --version
git config --global user.name "Prénom Nom"
git config --global user.email "adresse-de-votre-compte-github@exemple.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --global --list
```

**Vérification :** `git --version` affiche un numéro de version, et la dernière commande affiche votre nom et votre adresse. Utilisez l'adresse de votre compte GitHub, pour que vos commits soient rattachés à votre profil.

## Partie 1 : cloner le dépôt et regarder autour (10 minutes)

**Objectif :** avoir une copie du dépôt sur votre ordinateur.

```bash
git clone https://github.com/pfe-info-uhbc-2027/git-entrainement.git
cd git-entrainement
git status
git log --oneline
git branch -a
git remote -v
```

**Que signifient ces commandes ?**
- `clone` copie le dépôt (tout l'historique) dans un nouveau dossier.
- `status` dit sur quelle branche vous êtes et ce qui a changé.
- `log` liste les commits ; `branch -a` liste les branches ; `remote -v` montre l'adresse de GitHub (`origin`).

**Vérification :** `git status` affiche `On branch main` et `nothing to commit, working tree clean`.

Si Git demande un mot de passe : voir le début de [DEPANNAGE.md](DEPANNAGE.md).

## Partie 2 : première branche, premier commit, premier push (15 minutes)

**Objectif :** envoyer votre première modification sur GitHub, sans toucher à `main`.

```bash
git switch main
git pull
git switch -c entrainement/prenom
```

Créez votre fiche en copiant le modèle, puis modifiez-la avec votre éditeur :

```bash
cp modeles/fiche-participant.md participants/prenom-nom.md
```

Sous Windows (PowerShell), utilisez `copy modeles\fiche-participant.md participants\prenom-nom.md`. Ouvrez le fichier, remplacez « Prénom Nom », remplissez les lignes, enregistrez. Puis :

```bash
git status
git diff
git add participants/prenom-nom.md
git status
git commit -m "Ajoute la fiche de Prénom"
git push -u origin entrainement/prenom
```

**Que se passe-t-il ?**
- `switch -c` crée une branche et vous y place : vos modifications n'affectent pas `main`.
- `add` met le fichier dans la zone « prête pour le commit » ; `commit` enregistre une étape avec un message.
- `push -u` envoie la branche sur GitHub ; le `-u` n'est nécessaire que la première fois.

**Vérification :** sur GitHub, ouvrez le dépôt, onglet « Branches » : votre branche `entrainement/prenom` apparaît, et elle contient votre fiche.

## Partie 3 : la pull request et la relecture (20 minutes)

**Objectif :** faire fusionner votre travail dans `main` après relecture par un coéquipier.

1. Sur GitHub, cliquez sur « Compare & pull request » (bandeau jaune) ou sur l'onglet « Pull requests » puis « New pull request ».
2. Vérifiez : base `main`, comparaison `entrainement/prenom`. Remplissez le modèle (ce que fait la modification, partie de l'atelier).
3. Dans « Reviewers », choisissez un coéquipier : **A est relu par B, B par C, C par A**.
4. Cliquez sur « Create pull request ».
5. **Le relecteur** ouvre la pull request, onglet « Files changed », vérifie que seule la fiche du participant est ajoutée, clique sur « Review changes », choisit « Approve » (ou « Comment » avec une remarque), puis « Submit review ».
6. **L'auteur** clique sur « Squash and merge », puis « Confirm squash and merge », puis « Delete branch ».

Revenez sur votre ordinateur :

```bash
git switch main
git pull
git fetch --prune
git branch -D entrainement/prenom
```

**Pourquoi `-D` et pas `-d` ?** Avec « Squash and merge », GitHub regroupe vos commits en un seul nouveau commit ; Git ne voit donc pas votre branche locale comme « fusionnée » et refuse `-d`. Vous pouvez utiliser `-D` à condition que votre pull request soit bien fusionnée.

**Vérification :** votre fiche apparaît dans `participants/` sur `main`, et `git branch` ne liste plus `entrainement/prenom`.

## Partie 4 : récupérer le travail des autres avec `pull` (10 minutes)

**Objectif :** voir comment les modifications des coéquipiers arrivent chez vous.

```bash
git switch main
git pull
ls participants/
git log --oneline --graph --all -10
```

(Sous PowerShell, utilisez `dir participants` au lieu de `ls participants/`.)

Attendez que d'autres participants aient fusionné leur pull request, puis refaites `git pull` : leurs fiches apparaissent dans le dossier.

**À retenir :** `git pull`, c'est `git fetch` (télécharger) suivi de `git merge` (fusionner). Faites toujours `git pull` sur `main` avant de créer une nouvelle branche.

**Vérification :** vous voyez au moins les fiches de vos deux coéquipiers dans `participants/`.

## Partie 5 : voir ses modifications et les annuler (10 minutes)

**Objectif :** ne pas avoir peur de se tromper.

```bash
git switch main
git pull
git switch -c entrainement/prenom-annuler
```

Ouvrez votre fiche dans `participants/`, ajoutez une ligne « ceci est une erreur », enregistrez. Puis :

```bash
git status
git diff
git restore participants/prenom-nom.md
git status
```

Recommencez : ajoutez la ligne, puis :

```bash
git add participants/prenom-nom.md
git status
git restore --staged participants/prenom-nom.md
git restore participants/prenom-nom.md
git status
```

**Vérification :** après chaque `restore`, `git status` indique que l'arbre de travail est propre.

Pour changer de branche en laissant du travail inachevé, utilisez `git stash` puis `git stash pop` (voir l'aide-mémoire). Revenez ensuite sur `main` :

```bash
git switch main
git branch -D entrainement/prenom-annuler
```

## Partie 6 : provoquer et résoudre un conflit (25 minutes)

**Objectif :** comprendre qu'un conflit n'est pas une catastrophe. Cet exercice se fait à deux : **A** et **B** de la même équipe (C observe, puis fera la relecture).

Le fichier `equipes/equipe/conflit.md` contient une liste dont la première ligne est : « Couleur choisie par l'équipe : à définir ».

**A et B**, chacun de son côté :

```bash
git switch main
git pull
git switch -c conflit/prenom
```

Ouvrez `equipes/equipe/conflit.md`. **A** remplace « à définir » par une couleur (par exemple « bleu »). **B** remplace « à définir » par une autre couleur (par exemple « vert »), sur la même ligne. Puis, chacun :

```bash
git add equipes/equipe/conflit.md
git commit -m "Choisit une couleur pour l'équipe"
git push -u origin conflit/prenom
```

**A** ouvre une pull request et la fusionne (comme en partie 3, relue par C). **Attendez que la fusion de A soit faite.**

**B** ouvre sa pull request : GitHub indique « This branch has conflicts that must be resolved ». C'est normal. B résout le conflit sur son ordinateur :

```bash
git fetch
git merge origin/main
```

Git affiche `CONFLICT (content): Merge conflict in equipes/equipe/conflit.md`. B ouvre le fichier et voit :

```
<<<<<<< HEAD
- Couleur choisie par l'équipe : vert
=======
- Couleur choisie par l'équipe : bleu
>>>>>>> origin/main
```

La partie entre `<<<<<<<` et `=======` est la version de B ; la partie entre `=======` et `>>>>>>>` est celle de A. B **discute avec A** pour choisir la couleur finale, garde **une seule** ligne (par exemple « Couleur choisie par l'équipe : bleu et vert »), et **supprime les trois lignes de marquage**. Puis :

```bash
git status
git add equipes/equipe/conflit.md
git commit -m "Résout le conflit sur la couleur"
git push
```

La pull request de B n'a plus de conflit : C la relit, B la fusionne.

**Vérification :** sur `main`, le fichier `conflit.md` ne contient ni `<<<<<<<`, ni `=======`, ni `>>>>>>>`, et la ligne de couleur est celle décidée ensemble.

**À retenir :** un conflit apparaît quand deux personnes modifient la même ligne. Pour en avoir moins : travaillez dans vos dossiers, faites `git pull` souvent, et fusionnez vos pull requests rapidement.

## Partie 7 : partir de la branche d'un coéquipier (15 minutes)

**Objectif :** reproduire ce que **B** et **C** feront au jalon J1, quand ils devront partir de la branche de **A** avant qu'elle soit fusionnée.

**A** :

```bash
git switch main
git pull
git switch -c equipe-api/prenom
```

A crée le fichier `equipes/equipe/api.md` avec une phrase (« L'API est prête »), puis :

```bash
git add equipes/equipe/api.md
git commit -m "Ajoute le fichier de l'API"
git push -u origin equipe-api/prenom
```

A prévient le groupe : « Ma branche est publiée ».

**B** (et C de même, avec son propre fichier) :

```bash
git fetch
git branch -a
git switch -c equipe-web/prenom origin/equipe-api/prenom
ls equipes/equipe/
git log --oneline -5
```

B voit le fichier `api.md` de A et son commit dans l'historique. B crée `equipes/equipe/web.md` (C créera `mobile.md`), puis :

```bash
git add equipes/equipe/web.md
git commit -m "Ajoute le fichier du web"
git push -u origin equipe-web/prenom
```

**Vérification :** la branche de B sur GitHub contient `api.md` et `web.md`.

**À retenir :** `git switch -c nouvelle-branche origin/autre-branche` crée votre branche **à partir** de celle d'un coéquipier, avec ses commits. Si A ajoute ensuite de nouveaux commits, B les récupère avec `git fetch` puis `git merge origin/equipe-api/prenom` (adapter le nom de la branche).

Cette partie n'a pas besoin de pull request ; vous pouvez en ouvrir une pour vous exercer, mais fusionnez d'abord la branche de A, puis celle de B.

## Partie 8 : ne jamais envoyer un secret (10 minutes)

**Objectif :** comprendre à quoi sert le `.gitignore` et comment réagir à une erreur.

```bash
git switch main
git pull
git switch -c entrainement/prenom-secret
```

Créez un fichier `.env` à la racine, avec une ligne `MOT_DE_PASSE=faux-mot-de-passe-pour-l-atelier`. Puis :

```bash
git status
git check-ignore -v .env
```

**Vérification 1 :** `git status` ne montre **pas** `.env` : le `.gitignore` l'a écarté. `check-ignore` indique la règle responsable.

Maintenant, simulez une erreur : créez un fichier `mot-de-passe.txt` avec une ligne quelconque (fausse), puis :

```bash
git add mot-de-passe.txt
git commit -m "Ajoute par erreur un mot de passe"
git log --oneline -3
```

Vous vous rendez compte de l'erreur **avant** de pousser :

```bash
git reset --soft HEAD~1
git restore --staged mot-de-passe.txt
git status
```

Supprimez ensuite le fichier `mot-de-passe.txt` de votre dossier.

**Vérification 2 :** `git log --oneline -3` ne montre plus le commit fautif, et le fichier n'est plus suivi.

**À retenir :** si le secret a **déjà été poussé**, il est considéré comme public. Changez-le tout de suite et prévenez l'encadreur : supprimer le fichier dans un nouveau commit ne suffit pas, car Git garde l'historique.

Nettoyez :

```bash
git switch main
git branch -D entrainement/prenom-secret
```

## Partie 9 : annuler un commit déjà poussé avec `revert` (10 minutes)

**Objectif :** réparer une erreur sans réécrire l'historique.

```bash
git switch main
git pull
git switch -c entrainement/prenom-revert
```

Ajoutez une ligne « erreur à annuler » à votre fiche `participants/prenom-nom.md`, puis :

```bash
git add participants/prenom-nom.md
git commit -m "Ajoute une ligne par erreur"
git push -u origin entrainement/prenom-revert
git log --oneline -3
git revert HEAD
git push
git log --oneline -4
```

`git revert HEAD` crée un **nouveau** commit qui annule le dernier, sans effacer l'historique. Quand le message de commit s'ouvre dans un éditeur, enregistrez et fermez simplement.

**Vérification :** votre fiche est revenue à son état d'avant, et l'historique montre deux commits (l'erreur, puis son annulation).

Vous pouvez supprimer la branche sur GitHub (page « Branches », icône de corbeille) et en local :

```bash
git switch main
git branch -D entrainement/prenom-revert
```

## Partie 10 : la routine de tous les jours (5 minutes)

À partir de demain, au quotidien, vous faites :

1. `git switch main`, puis `git pull`.
2. `git switch -c role/sujet-court` (une branche par tâche).
3. Travailler, puis `git status`, `git add`, `git commit -m "..."`.
4. `git push -u origin role/sujet-court`.
5. Ouvrir la pull request, la faire relire, la fusionner.
6. `git switch main`, puis `git pull`.

Règles à retenir : **jamais de `git push --force`**, jamais de poussée directe sur `main` (dans le vrai projet, à partir du jalon J2), jamais de secret dans le dépôt, au moins un commit par semaine.

## Fiche de contrôle

Cochez ce que vous avez réussi, et montrez la fiche à l'encadreur.

- [ ] Partie 0 : Git configuré
- [ ] Partie 1 : dépôt cloné
- [ ] Partie 2 : ma branche et ma fiche sont sur GitHub
- [ ] Partie 3 : ma pull request est relue et fusionnée
- [ ] Partie 4 : je vois les fiches des autres après un `git pull`
- [ ] Partie 5 : j'ai annulé une modification
- [ ] Partie 6 : j'ai résolu un conflit (A et B)
- [ ] Partie 7 : j'ai créé une branche à partir de celle d'un coéquipier
- [ ] Partie 8 : je sais ce que fait `.gitignore` et comment réagir à une erreur
- [ ] Partie 9 : j'ai utilisé `git revert`
