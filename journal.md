## Étape 3 - Prédiction

Je pense que git branch -vv affichera [origin/main].
Cela désigne la branche de suivi distante associée à ma branche locale main grâce à l'option -u.

Ma prédiction est confirmée, aucun écart constaté.

### Résultat de git remote -v


origin  git@github.com:fremondieremalo/demo-git-fremondiere.git (fetch)
origin  git@github.com:fremondieremalo/demo-git-fremondiere.git (push)


### Résultat de git branch -vv


* main 3e5e9d5 [origin/main] Initialisation du dépôt

## Étape 7 - Prédiction à 11h04

Je prévois un fast-forward, car seul le dépôt distant possède un nouveau commit et je n'ai effectué aucun commit local depuis

Ma prédiction est bonne, git a effectué un fast-forward sans conflit ni commit de fusion

### Résultat de git pull


remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 1.02 KiB | 1.02 MiB/s, done.
From github.com:fremondieremalo/demo-git-fremondiere
   42b649e..55bd742  main -> origin/main
Updating 42b649e..55bd742
Fast-forward
 README.md | 2 ++
 1 file changed, 2 insertions(+)
