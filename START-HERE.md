# START HERE

## Votre setup

Au commencement, il y avait git. Commencez donc par installer git avec le package manager d'Alpine Linux, `apk`:

`apk add git`

Une fois git installé, vous pouvez instancier un repo à la racine de votre projet, `/app/repo`. Si vous ne savez pas où vous êtes, la commande `pwd` pourrait vous aider...

Une fois dans le bon répertoire, initialisez le repo :
`git init -b main`

Déclarez ensuite votre identité git avec les commandes suivantes :
`git config --global user.email "your@email.com"`
`git config --global user.name "Your Name"`

Une fois votre repo instancié, créez un fichier `.gitignore` pour éviter de commit les fichiers Markdown (fichiers `.md`). Ce `.gitignore` doit figurer dans votre premier commit. Ce commit doit s'appeler "Add .gitignore".

Vérifiez enfin avec `tig` que c'est bien le cas (`tig` n'est pas installé, vous devrez l'installer avec `apk ...`).

Pour l'édition de texte en ligne de commandes, nous recommandons l'éditeur `helix` (que vous pouvez aussi installer via `apk`). Mais n'importe quel éditeur fera l'affaire !


## On code !

Vous pouvez maintenant commencer à coder !

Pour accéder au man, commencez par installer aussi les packages suivant avec `apk` :
`man-db` et `coreutils-doc`

Vous pouvez prendre les groupes d'exercice dans l'ordre que vous voulez. Cependant, comme ils sont de difficulté croissante, nous recommandons de les traiter dans l'ordre.

Rappelez-vous que vous ne devez commit que sur une branche liée au groupe. Et vous ne devez jamais commit sur la branche `main` ! Commencez donc par créer une branche (on rappelle que la branche doit porter le nom du dossier dans lequel vous allez coder).

Une fois ceci fait, chaque dossier `groupe-n` contient un fichier avec les instructions. Il vous donnera précisément les fichiers à commit dans chaque groupe.


_Happy Hacking!_
