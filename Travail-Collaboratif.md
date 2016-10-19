Travail collaboratif sur le projet de traduction française StoneHearth.

## Les outils : 
* Git
* Editeur de texte (Sublime Text2 ou NotePad++ ou autres).

## Procédure de travail

### Les branches
* Branch de production : master
* Branch de développement : example_translate
* Branch des releases (Pas encore activé : bientôt)

### Cycle de travail
1- Avant de commencer le travail sur de la traduction, il faut vérifier que ça branche local (sur votre ordinateur) master soit d'actualité avec celle sur le cloud : pour cela utiliser le __fetch__ .

```Git
$ git fetch
   
branch local "master"
|
v
a---b  branch "master" (cloud)
    ^
    |
    tag "v1.0"
```

2- Si votre local n'est pas identique à la cloud master, cela veut dire qu'une autre personne a travaillé et publier sa version final sur la branch de production master. Dans ce cas, pas de panique, il vous suffit de faire un __pull__ .
Cela va mettre à jour votre local et vous serez à jour pour la suite.

Si votre local est identique à la cloud master, vous pouvez commencer la suite.

```Git
$ git pull origin master
   
    branch local "master"
    |
    v
a---b  branch "master" (cloud)
    ^
    |
    tag "v1.0"
```

3- Une fois votre local master prêt, il vous faut faire une nouvelle branch de travail.
Il est normal de ne pas travailler sur la master, car vous n'êtes pas seul et que d'autre peuvent interagir avec la master. Pour cela, vous faites une nouvelle __branch__ suivit du nom du travail que vous allez effectué.
`git branch example_translate` 
Puis vous devez pointer sur cette branch pour que l'écrire se fasse dessus en faisant un __checkout__ dessus.
`git checkout example_translate`

```Git
$ git branch example_translate
$ git checkout example_translate

     branch "example_translate"
      |
      v
      c
     /
a---b  branch "master"
    ^
    |
    tag "v1.0"
```

4- A partir d'ici vous pouvez travailler autant de temps que vous voulez sur votre contenu.
Il reste cependant bon de faire des commits sur votre branch local ou branch cloud après chaque étape importante de traduction (avec des descriptions en anglais : pour éviter les accents et autre ponctuation de la langue française qui posent problème).

```Git
$ git commit -m "Example update - line 5 to 6"

         branch "example_translate" (message : "Example update - line 5 to 6")
          |      
          v
      c---d
     /
a---b  branch "master"
    ^
    |
    tag "v1.0"
```

5- Dès le premier commit sur la branch cloud, vous pouvez faire une demande de "Pull Request", afin de voir vos modifications avec un niveau d'interface et aussi pour partager le fait que votre travail est en cours et qu'il constitue les points en questions. Cela permet aussi de réserver certaine partie du Json.

6- Quand vous avez achevez le travail sur votre branch, il vous faut la merge avec la production (si elle a été accepté par les autres contributeurs); Mais __ATTENTION__ ce n'est pas si simple, il vous faut avant tout vous dire que d'autre ont travaillés et qu'il serait dommage de supprimer leurs travaux.

Pour cela, il vous faut faire remonter l'ensemble de vos commits, au dessus du dernier commit de la master cloud (Je précise qu'il faut que votre local master soit à jours : voir les points 1 et 2). Pour ce faire il vous faut faire un __rebase__ .
```Git
(Avant)
          C---D---G example_translate
         /
    A---B---E---F master

$ git rebase master example_translate
(Après)
                   C'---D'---G' example_translate
                  /
    A---B---E---F master

```

Si vous faites une étude des branchs avec la commande __log__ : 
```Git
(Avant)
$ git log --oneline --graph --decorate -5 --all

* 99aaaa (HEAD, tag: release1_2_1, origin/master, master) Fix translate orc
|  * 88aaaa (origin/example_translate, example_translate) Translation Example By Toto
| /
* 77ffff (tag: release1_2_0) Translate orc story
* 4422dd (tag: release1_1_1) Fix translate goblin 
* 22ccAA (tag: release1_1_0) Translate goblin story

(Après)
$ git log --oneline --graph --decorate -5 --all

* 5555aa (origin/example_translate, example_translate) Translation Example By Toto
* 99aaaa (HEAD, tag: release1_2_1, origin/master, master) Fix translate orc
* 77ffff (tag: release1_2_0) Translate orc story
* 4422dd (tag: release1_1_1) Fix translate goblin 
* 22ccAA (tag: release1_1_0) Translate goblin story

```
Vous allez voir par magie que tous vos commits ne démarre plus du commit avant le commencement de vos modifications, mais avant le dernier commit actuel de la branch master.

Maintenant votre branch est apte à faire un __merge__ afin que votre travail abouti arrive sur la branch de production.
```Git
$ git checkout origin master
$ git merge example_translate

(Sans rebase)
          C'---D'---G' example_translate
         /           \
 A---B---E---F-------I master
                     ^
                     | 
                     merge example_translate to master (Auto commit, 
                     si vous n'avez pas fait de rebase : commit pollution)

(Avec rebase)
                              example_translate
 A---B---E---F---C'---D'---G' master

```
(il faut savoir que le merge cloture automatiquement le Pull Request que vous aviez créé dans l'interface du site gitHub.)

Voila, maintenant vous connaissez les bonnes pratiques d'un git.
Tout ceci est ici pour éviter d'avoir des pertes de données, des conflits, une meilleur lisibilité du travail.

### Version & Release