Git 
* Historique des modifications
* Fusion des modifications faites simultanément
* Branches : développer sans risque de tout casser en production, avec possibilité de laisser tomber la branche à tout moment.

Git est distribué (décentralisé) : l'historique des modifications est d'abord local (commits) puis centralisé - alors que sur Mercurial par exemple tout est centralisé. 
À chaque modification il y a une requête serveur, donc c'est plus long.

# Installation

## Windows

Télécharger l'installateur.
L'option "Windows Explorer Integration" permet de lancer des commandes git à partir de l'explorateur de fichiers, dans le menu contextuel du clic-droit.
On peut choisir dans quel environnement fonctionnera la commande git : seulement dans Git Bash, dans Git Bash et CMD/Powershell, ou dans Git Bash et CMD/Powershell, en ajoutant et en surchargeant certaines commandes de CMD/Powershell avec des commandes Bash utiles.
Les sauts de lignes Windows (LF) sont différents des sauts de lignes Unix (CRLF). L'option recommandée est de convertir ces sauts de lignes en CRLF au moment du commit.
Si après installation, git --help n'affiche une erreur, il faudra ajouter manuellement au PATH système l'adresse vers le sous-répertoire bin dans le dossier d'installation de Git (par défaut dans Program Files (x86)), puis fermer le terminal CMD/Powershell et le relancer.

## Linux

Saisir la commande $ apt-get install git dans le terminal, puis git --help (il n'est pas nécessaire de redémarrer le terminal)

## MacOS

Télécharger l'installateur. Contrairement à la version Windows aucune option n'est proposée.
Après installation, ouvrir un terminal et faire git --help.

Temps passé : 10:57
Prochaine vidéo : https://www.youtube.com/watch?v=chhVBZfRFgI&index=5&list=PLjwdMgw5TTLXuY5i7RW0QqGdW0NZntqiP