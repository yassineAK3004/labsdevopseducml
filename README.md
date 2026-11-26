# TP_GiT — lab Git

Travail de Mohamed Reda Boujir. Les étapes sont réalisées par automatisation à partir des captures du lab 295.

## Consulter le travail

- Branche `main` : `description.txt`, programme Java et fusion de `fr-main`.
- Branche [fr-main](https://github.com/whosredais/TP_GiT/tree/fr-main) : un commit pour la méthode main, puis un commit distinct pour chaque println.
- Branche [sandwich](https://github.com/whosredais/TP_GiT/tree/sandwich) : recettes et sept commits portant chacun sur un seul fichier.

## Lancer Java

```sh
javac -encoding UTF-8 Test.java
java Test
```

Sortie attendue :

```text
1
2
3
```

## Vérifier Git

```sh
git log --graph --oneline --all
git show --no-patch --pretty=%P HEAD~1
git log --oneline fr-main -- Test.java
git log --oneline sandwich
git status
```

La branche principale de ce dépôt est `main`, l'équivalent de `master` dans les captures. La fusion utilise `--no-ff` pour conserver un véritable commit à deux parents ; sans cette option, cet historique permettrait une avance rapide.

## Réalisation et adaptations

Les commandes locales add, commit, diff, reset, checkout, clone et merge ont été exécutées. Le premier commit de description.txt a été créé sans `-m`, avec un éditeur automatisé qui renseigne le message. L'exercice avancé de branches est réalisé dans ce dépôt pour rendre le résultat consultable ; le dépôt public `lachgar/cc` a aussi été cloné et exploré localement, sans modification de son dépôt distant.

La publication GitHub est faite avec le connecteur GitHub, sans mot de passe ni clé SSH, car aucun accès GitHub utilisable par Git n'est configuré sur ce PC. Il s'agit d'une publication par API ; la commande `git push` vers GitHub n'est donc pas prétendue exécutée. Les SHA GitHub diffèrent des SHA du travail local. La branche distante sandwich part du premier commit de description et conserve ce fichier ; les sept commits de recettes portent chacun sur un seul fichier.

Les états transitoires (untracked, staging, annulation et detached HEAD) sont consignés dans les preuves locales livrées avec le lab. Un clone ne conserve pas à lui seul ces états.

## Pour réviser

- `git diff` : working directory contre index.
- `git diff --cached` : index contre dernier commit.
- `git add` prépare ; `git commit` enregistre localement ; `git push` publie.
- `git reset fichier` retire de l'index en conservant les modifications locales.
- `git checkout -- fichier` restaure le fichier depuis l'index ; ici l'index correspond au dernier commit après reset, ou quand il est resté propre.
- `git checkout SHA` détache HEAD ; revenir avec `git checkout main` (ou `master` dans sandwich).
- `git branch nom` crée sans basculer ; `git checkout nom` bascule.
- `git pull` récupère et intègre les changements ; dans ce lab, la synchronisation reste une avance rapide.
- Un fichier supprimé localement se restaure avec `git checkout -- fichier` s'il est encore suivi dans l'index.
