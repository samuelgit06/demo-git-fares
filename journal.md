# Journal TP 05 — Dépôt distant et remotes

## Étape 1 et 2 — Création du dépôt et premier push

- Création du dépôt distant `https://github.com/samuelgit06/demo-git-fares.git` (sans README ni `.gitignore`).
- Passage de `origin` en HTTPS (`git remote set-url origin https://github.com/samuelgit06/demo-git-fares.git`) suite au blocage du port SSH (22) sur le réseau local.
- Premier push réussi avec `git push -u origin main` (`branch 'main' set up to track 'origin/main'`), puis clonage dans `~/test-git/demo-git-fares` pour isoler le TP 05.

## Étape 3 — Suivi de branche (`git branch -vv`)

- **Prédiction :** `git branch -vv` doit afficher la branche locale `main`, l'empreinte et le titre du dernier commit (`50eeccd Prépare le dépôt pour le TP 05`), ainsi que `[origin/main]` entre crochets pour indiquer la branche distante suivie (*upstream*).
- **Observation :** `* main 50eeccd [origin/main] Prépare le dépôt pour le TP 05` — la prédiction correspond à la sortie obtenue.

## Étape 4 — Ajout et suppression d'un remote secondaire

- Ajout temporaire du remote `ssh-origin` pointant vers `git@github.com:samuelgit06/demo-git-fares.git` (`git remote add ssh-origin ...`), vérifié avec `git remote -v` (4 lignes : `origin` en HTTPS et `ssh-origin` en SSH).
- Suppression de `ssh-origin` avec `git remote remove ssh-origin`, laissant uniquement `origin` en HTTPS.

## Étape 5 — Création et publication de README.md

- Ajout de `README.md` (2 lignes : `demo-git-fares` et `Samuel`), commit `b9d62d6` et `git push` vers `origin/main`.

$ git pull
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 1.03 KiB | 105.00 KiB/s, done.
From <https://github.com/samuelgit06/demo-git-fares>
   b9d62d6..258c6bc  main       -> origin/main
Updating b9d62d6..258c6bc
Fast-forward
 README.md | 1 +
