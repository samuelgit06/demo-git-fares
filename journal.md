Journal de bord — TP 04 : Maîtriser les fusions

1. Fusion en avance rapide (Fast-Forward)

Prédiction avant fusion : Je m'attends à ce que Git ne crée pas de commit de fusion, car la branche `main` n'a reçu aucun nouveau commit depuis la création de `feature-a`.
Observation : Git a simplement avancé le pointeur `main` sur le dernier commit de `feature-a` (mode *Fast-Forward*). L'historique reste totalement linéaire.

git lg:
    87962d2 (HEAD -> main, feature-a) ajoute une ligne sur feature-a
    ce0cab4 Commit initial sur main


2. Commit de fusion sans avance rapide (`--no-ff`)

fares@SamsLAPTOP MINGW64 /E/ESAIP ING4/merge-lab (main)
$ git lg
*   c3cfc97 (HEAD -> main, feature-c) Merge branch 'feature-b'
|\
| * 7513418 (feature-b) un commit sur feature-b
* | 4ad000c un commit sur main, sur un autre fichier
|/
* 87962d2 (feature-a) ajoute une ligne sur feature-a
* ce0cab4 Commit initial sur main


3. Provocation et résolution d'un conflit


Auto-merging fichier.txt
CONFLICT (content): Merge conflict in fichier.txt
Automatic merge failed; fix conflicts and then commit the result.

Ligne 1
<<<<<<< HEAD
Ligne 2 modifiee sur main
=======
Ligne 2 modifiee sur feature
>>>>>>> feature-c-propre
Ligne 3

fares@SamsLAPTOP MINGW64 /E/ESAIP ING4/merge-lab (main)
$ git lg
*   b7e1b6e (HEAD -> main) Resout le conflit de fusion sur fichier.txt
|\
| * a68a207 (feature-c-propre) Modifie la ligne 2 sur feature
* | 9b2591e Modifie la ligne 2 sur main
* |   c3cfc97 (feature-c) Merge branch 'feature-b'
|\ \
| * | 7513418 (feature-b) un commit sur feature-b
* | | 4ad000c un commit sur main, sur un autre fichier
|/ /
* / 87962d2 (feature-a) ajoute une ligne sur feature-a
|/
* ce0cab4 Commit initial sur main
