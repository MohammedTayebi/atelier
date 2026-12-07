# Dépannage

Si un message d'erreur vous bloque, cherchez-le ici. Si vous ne trouvez pas la solution, copiez le message **en entier** et envoyez-le dans le groupe.

## Authentification et accès

**Git demande un nom d'utilisateur et un mot de passe, et refuse celui de mon compte.**
GitHub n'accepte plus le mot de passe du compte pour `git`. Utilisez la connexion par navigateur : sous Windows, installez ou mettez à jour Git for Windows (il inclut le Git Credential Manager) ; sous macOS ou Linux, installez le GitHub CLI et lancez `gh auth login`.

**`remote: Permission denied` ou erreur 403 ou « repository not found ».**
Vous n'avez pas encore accès au dépôt. Vérifiez que vous avez accepté l'invitation à l'organisation (e-mail de GitHub), que la double authentification est activée sur votre compte, et que vous êtes connecté avec le bon compte.

## Envoyer et récupérer

**`! [rejected] ... (fetch first)` ou `non-fast-forward` lors d'un `git push`.**
Quelqu'un a poussé avant vous sur la même branche. Faites `git pull`, résolvez un éventuel conflit, puis `git push`. Ne faites **jamais** `git push --force`.

**`You have divergent branches and need to specify how to reconcile them`.**
Lancez une fois : `git config --global pull.rebase false`, puis refaites `git pull`.

**`error: Your local changes to the following files would be overwritten`.**
Vous avez des modifications non enregistrées. Soit vous les commitez (`git add`, `git commit`), soit vous les mettez de côté (`git stash`, puis `git stash pop` plus tard).

## Mauvais endroit ou mauvais état

**`fatal: not a git repository`.**
Vous n'êtes pas dans le dossier du dépôt. Faites `cd git-entrainement` (ou le nom de votre dossier), puis `git status`.

**J'ai commité sur `main` par erreur (et rien n'est encore poussé).**
```bash
git switch -c ma-branche      # la nouvelle branche garde vos commits
git switch main
git reset --hard origin/main  # remet main comme sur GitHub (attention : efface les commits locaux de main)
git switch ma-branche
```
Si vous hésitez, demandez de l'aide avant de lancer `git reset --hard`.

**J'ai poussé sur `main` par erreur.**
Prévenez l'encadreur. Ne tentez pas de réparer avec `--force`.

**`HEAD detached` (« tête détachée »).**
Vous avez regardé un ancien commit. Faites `git switch main` pour revenir.

**Git a ouvert un éditeur bizarre (vim) après `git commit` sans `-m`.**
Pour quitter sans enregistrer : touche Échap, puis `:q!` et Entrée. Pour enregistrer : Échap, puis `:wq` et Entrée. La prochaine fois, utilisez `git commit -m "message"`.

## Conflits

**`CONFLICT (content): Merge conflict in ...`.**
C'est normal, pas une erreur grave : voir la partie 6 de l'atelier. Ouvrez le fichier, cherchez les lignes `<<<<<<<`, `=======` et `>>>>>>>`, gardez la bonne version, supprimez les trois lignes de marquage, puis `git add fichier` et `git commit`.

**`refusing to merge unrelated histories`.**
Vous avez probablement créé le dossier avec `git init` au lieu de cloner. Supprimez le dossier et reclonez le dépôt.

## Secrets

**J'ai commité un mot de passe ou un fichier `.env`.**
- Si vous n'avez **pas encore poussé** : `git reset --soft HEAD~1`, retirez le fichier (`git restore --staged fichier`), ajoutez-le à `.gitignore`.
- Si vous avez **déjà poussé** : le secret est considéré comme public. Changez-le immédiatement (nouveau mot de passe, nouvelle clé), puis prévenez l'encadreur. Supprimer le fichier dans un nouveau commit ne suffit pas : Git garde l'historique.
