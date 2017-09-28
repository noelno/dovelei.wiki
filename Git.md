* Historique des modifications
* Fusion des modifications faites simultanément
* Branches : développer sans risque de tout casser en production, avec possibilité de laisser tomber la branche à tout moment.

Git est distribué (décentralisé) : l'historique des modifications est d'abord local (commits) puis centralisé - alors que sur Mercurial par exemple tout est centralisé.  
À chaque modification il y a une requête serveur, donc c'est plus long.

# Installation

## Windows

Télécharger l'installateur.

L'option "Windows Explorer Integration" permet de lancer des commandes git à partir de l'explorateur de fichiers, dans le menu contextuel du clic-droit.  

On peut choisir dans quel environnement fonctionnera la commande git : **seulement dans Git Bash**, **dans Git Bash et CMD/Powershell**, ou **dans Git Bash et CMD/Powershell**, en ajoutant et en surchargeant certaines commandes de CMD/Powershell avec des commandes Bash utiles.

Les sauts de lignes Windows (LF) sont différents des sauts de lignes Unix (CRLF). L'option recommandée est de convertir ces sauts de lignes en CRLF au moment du commit.

Si après installation la commande `git --help` retourne une erreur, il faudra ajouter manuellement au PATH système l'adresse vers le sous-répertoire `bin` dans le dossier d'installation de Git (par défaut dans `Program Files (x86)`), puis fermer le terminal CMD/Powershell et le relancer.  

## Linux

Saisir la commande `apt-get install git` dans le terminal, puis `git --help` pour vérifier que tout fonctionne (il n'est pas nécessaire de redémarrer le terminal)  

## MacOS

Télécharger l'installateur. Contrairement à la version Windows aucune option d'installation n'est proposée.   
Après installation, ouvrir un terminal et faire `git --help` pour vérifier que tout fonctionne.

# Premiers pas 

`git init` | initialise le versioning git dans le répertoire courant. Crée un dossier .git dans le répertoire courant qui contiendra toute la configuration et l'historique git.  
`git help config` | affiche la liste des options de configuration  
`git config --global user.email "contact@noelno.fr"` | email identifiant (obligatoire)  
`git config --global user.name "noelno"` | nom identifiant (obligatoire)  
`git status` | voir le statut du repo (fichiers trackés, status du commit…)  
`git add monfichier.md` | ajoute le fichier monfichier.md à la liste des fichiers à versionner  

Stage : zone intermédiaire avant commit.   
Quand un fichier est crée, modifié ou supprimé, pour que l'existence, le changement ou la non-existence de ce fichier soit pris en compte et apparaîsse dans les versions, il faut les "stager". 
On peut donc faire des modifications sur plusieurs fichiers mais n'en committer que certains.  

`git add *.html` | "stage" tous les fichiers html non stagés  
`git add --all` ou `git add .` | "stage" tous les fichiers du répertoire. Avant de commit, penser à faire un `git status` pour vérifier si des fichiers ou répertoires n'ont pas été stagés par erreur.

`git commit -m "Mon premier commit"` | crée un commit des fichiers "stagés" ajoutés, modifiés ou supprimés depuis le dernier commit.   
On peut aussi écrire son message dans l'éditeur Vim en faisant simplement `git commit`  
`git commit -a -m "Mon commit"` | équivalent de `git add --all` + `git commit -m`  

Si des fichiers ou dossiers que l'on ne souhaite pas tracker apparaîssent dans le projet (par exemple des fichiers de configuration Windows/Mac), il est possible de les lister dans un fichier texte que l'on devra nommer .gitignore, à la racine du repo.

```
*.tmp
.DS_store
temp/
```

Ces fichiers n'apparaitront plus dans `git status`.

`git log` | Affiche la liste des commits  
`git log --oneline` | Affiche la liste des commits en abrégé (un commit par ligne)  
`git log -p *.md` | Affiche la liste des commits concernant des fichiers .md  
`git log -n 3 -p *.md` | Affiche la liste des trois derniers commits concernant des fichiers .md  
`git diff` | Affiche le différentiel des modifications depuis la dernière version stagée / committé. Si le fichier dans son état actuel a déjà été stagé, `git diff` ne fait rien.

GUI Git : SourceTree, Github Desktop…