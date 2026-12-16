# Journal TP 05 — Dépôt distant et remotes

## Étape 1 et 2 — Dépôt distant et push initial

- Dépôt public `demo-git-fares` relié en HTTPS (`origin`) suite au blocage SSH port 22, poussé avec `git push -u origin main`.

## Étape 3 — Suivi de branche (`git branch -vv`)

- Prédiction : affichage de `[origin/main]`, désignant la branche distante suivie (*upstream*) par `main`.
- Sorties de `git remote -v` et `git branch -vv` :
  - `origin  https://github.com/samuelgit06/demo-git-fares.git (fetch)` / `(push)`
  - `* main 50eeccd [origin/main] Prépare le dépôt pour le TP 05`

## Étape 4 — Second remote

- Ajout de `ssh-origin` en SSH (4 lignes affichées par `git remote -v`), puis suppression de `ssh-origin`.

## Étape 5 — Création de `README.md`

- Création de `README.md` (2 lignes : nom du projet et nom), commit `b9d62d6` et `git push`.

## Étape 7 — `git pull` après modification en ligne (étape 6)

- Prédiction (11:50) : avance rapide (*fast-forward*), sans commit de fusion ni conflit.
- Sortie de `git pull` :

  ```text
  remote: Enumerating objects: 5, done.
  remote: Counting objects: 100% (5/5), done.
  remote: Compressing objects: 100% (2/2), done.
  remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
  Unpacking objects: 100% (3/3), 1.03 KiB | 105.00 KiB/s, done.
  From [https://github.com/samuelgit06/demo-git-fares](https://github.com/samuelgit06/demo-git-fares)
     b9d62d6..258c6bc  main       -> origin/main
  Updating b9d62d6..258c6bc
  Fast-forward
   README.md | 1 +

Étape 8  git fetch après seconde modification en ligne
   $ git log --oneline --all --graph
- d455782 (origin/main, origin/HEAD) Add French phrase to README
- d770706 (HEAD -> main) Étape 7 : prédiction et sortie de git pull
- 258c6bc Add a new line to README with a personal note
- b9d62d6 Ajoute README.md
- 005417a Ajoute les notes des étapes 1 à 4 dans journal.md
- 50eeccd Prépare le dépôt pour le TP 05
- ca045af dernier commit
- b7e1b6e Resout le conflit de fusion sur fichier.txt
|\
| * a68a207 Modifie la ligne 2 sur feature
- | 9b2591e Modifie la ligne 2 sur main
- |   c3cfc97 Merge branch 'feature-b'
|\ \
| * | 7513418 un commit sur feature-b
- | | 4ad000c un commit sur main, sur un autre fichier
|/ /
- / 87962d2 ajoute une ligne sur feature-a
|/
- ce0cab4 Commit initial sur main

## Étape 11 (rejet push après amend)
To https://github.com/samuelgit06/demo-git-fares.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/samuelgit06/demo-git-fares.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.

## Étape 13 (prédiction force-with-lease - 2026-12-16 13:55)
- Prédiction : git push --force-with-lease va refuser car origin/main local ne correspond plus à la pointe actuelle sur GitHub (B1 a été poussé).

### Réponse Git verbatim (étape 13)
To https://github.com/samuelgit06/demo-git-fares.git
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to 'https://github.com/samuelgit06/demo-git-fares.git'

### Réponse Git verbatim (étape 13)
To [https://github.com/samuelgit06/demo-git-fares.git](https://github.com/samuelgit06/demo-git-fares.git)
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to '[https://github.com/samuelgit06/demo-git-fares.git](https://github.com/samuelgit06/demo-git-fares.git)'

## Étape 14 (sort de B1)
- Si je relançais git push --force-with-lease maintenant, B1 serait écrasé/remplacé sur la branche distante main par l'historique réécrit de A.

## Étape 15 (rebase origin/main et push)
error: cannot rebase: You have unstaged changes.
error: Please commit or stash them.
Everything up-to-date

- Message amendé : rejoué/réécrit pendant le rebase (ou remplacé si un conflit/amendement ultérieur intervient).
- Étape de correction : il fallait faire la correction du message **après** le rebase sur origin/main (une fois l'historique aligné sur B1) pour qu'elle reste propre sur la branche finale.

### Sorties finales étape 15
Current branch main is up to date.
To https://github.com/samuelgit06/demo-git-fares.git
   ff434b5..0e22a6e  main -> main

## Étape 18 (liens commit et Issue)
- URL du commit : <coller_url_commit>
- URL de l'Issue : <https://github.com/samuelgit06/demo-git-fares/issues/1>

[https://github.com/samuelgit06/demo-git-fares/commit/c3c53a0](https://github.com/samuelgit06/demo-git-fares/commit/5cec4fcedd4255a10d3d63dcf3d49b76f6493e39
