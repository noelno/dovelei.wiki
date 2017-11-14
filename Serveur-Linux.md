# Installation

## Prérequis

* Linux Debian
* 1Go de ram, 20Go de disque dur

## OVH

L'ip du VPS, le nom d'utilisateur (`root`) et le mdp sont envoyés par mail à l'inscription.  
Connexion en ssh : `ssh root@ip_du_vps` (par exemple `ssh root@150.94.68.69`)

# Commandes de base

## Navigation dans les répertoires

`ctrl -c` : arrête l'exécution d'une commande  
`cd /home` : chemin absolu vers le répertoire `home`  
`cd myfolder/mysubfolder` : chemin relatif vers le sous-répertoire `mysubfolder`  
`cd ../myfolder` : chemin relatif vers le dossier `myfolder`, au même niveau que le dossier courant (on remonte d'un cran)  
`cd ./myfolder` : chemin relatif par-rapport au dossier courant (équivaut à `cd myfolder`)  

`ls` : list  
`ls -a` : affiche les fichiers cachés  
`ls -la` : verbeux + fichiers cachés (les attributs sont combinables, équivaut à `ls -l -a`, à `ls -al`…)  
`ls -Ra` : affiche aussi le contenu des sous-répertoires du dossier courant  
`ls -t` : trie par date de modification  
`ls -F` : ajoute un slash en fin de nom de répertoire (permet de les différencier des fichiers)  
ls *.doc

## Création et suppression

`mkdir myfolder` : crée un répertoire nommé `myfolder` dans le répertoire courant  
`rmdir myfolder` : supprime le dossier `myfolder`, si vide  
`touch myfile` : crée un fichier vide nommé `myfile`  
`rm myfile` : supprime un fichier  
`rm -r myfolder` : supprime le dossier nommé myfolder ainsi que son contenu dans le répertoire courant.  
Fonctionne aussi avec les fichiers.  
`rm -r /` : attention, vide le serveur ! Vérifier le résultat avec `ls -laR` avant de lancer `rm -r`  

`mv monfichier ../mondossier` : déplace le fichier à l'adresse 1  vers l'adresse 2.  
Ici le fichier `monfichier` dans le répertoire courant va être déplacé au même niveau que le répertoire courant.  
`mv monfichier monfichierrenomme` : renomme le fichier `monfichier` en `monfichierrenomme`  
`cp monfichier monfichiercopie` : crée une copie du fichier `monfichier` appelée `monfichiercopie`  

`ln -s monfichier monliensymbolique` : crée un lien symbolique (raccourci) vers `monfichier`  
Attention : si votre lien symbolique est relatif, le lien cassera si le déplacez, et apparaîtra en rouge (d'où l'intérêt d'activer la coloration syntaxique dans les options).  
Faites un lien absolu vers le fichier pour éviter cela : `ln -s ~/monfichier monliensymbolique`.  

Activer la coloration syntaxique de la commande `ls` dans Debian : décommenter la ligne `alias ls='ls --color=auto'` dans le fichier .bashrc par défaut avec la commande `vi ~/.bashrc`. Cf la sous-section Vi(m) de ce fichier.  
`clear` : nettoie le terminal  
`exit` : quitte le terminal

# Permissions

La commande `ls -l` affiche les permissions de chaque répertoire et fichier. Par exemple `drwxr-xr-x`.  
Le premier caractère indique s'il s'agit d'un répertoire, d'un lien symbolique ou d'un fichier : directory (d), link (l) ou file (aucun caractère)

Ensuite il y a trois trigrammes (lot de trois caractères) : 
* 1er trigramme pour le propriétaire
* 2e trigramme pour le groupe
* 3e trigramme pour le reste du monde

Chaque trigramme peut contenir les permissions suivantes : read (r), write (w) et execute (x)  
`execute` pour un directory : droit d'accès au contenu du dossier.  
Exemple : `drwxr-xr-x` autorise l'utilisateur propriétaire à lire, écrire et exécuter le dossier, et aux autres (groupe et reste du monde) à lire et à accéder au contenu du dossier.  

La commande `chmod` permet de changer les permissions du fichier ou du dossier pour les autres (**o** pour others), le groupe (**g** pour group), tout le monde (**a** pour all), ou l'utilisateur propriétaire (**u** pour user)


chmod g+w fichier (ou dossier): le groupe a le droit de modifier le fichier/dossier
chmod g-w fichier : le groupe n'a plus le droit de modifier le fichier
en octal : read = 4, write = 2, execute = 1.
donc chmod 755 fichier équivaut à -rwxr-xr-x
chmod -R 755 dossier : récursif, applique la modification au contenu
chown john:doe : le propriétaire devient john et le groupe devient doe
chown :doe : change juste le groupe à doe
chown john : change juste le propriétaire à john

Architecture
/bin et /sbin : contient les programmes
/sbin/ifconfig : config réseau de la machine
/etc : toutes les configurations des programmes
/media : périphériques connectés à l'ordinateur
/mtn : point de montage (?)
/root : dossier home de  l'utilisateur root
/var/log : log
/home : dossier des utilisateurs

sudo -s : super admin
sudo apt-get update : actualise l'annuaire des packages disponibles
sudo apt-get upgrade : met à jour la distribution linux
sudo apt-get install htop : installe htop
sudo nano /etc/apt/sources.list : édite le fichier listes des dépôts. Adresse absolue obligatoire. La touche ^ correspond à ctrl
sudo !! : relance la commande précédente en sudo
sudovi : ouvre avec nano le fichier sudoers.tmp pour accorder les droits root à un utilisateur

Vi(m)
Intérêt : tous les raccourcis
mode navigation : utiliser les flèches pour déplacer le curseur
mode insertion : touche i, échap pour quitter
:wq : quitte vi
sudo apt-get install vim
.vimrc pour configurer vim

sudo apt-get install ssh

Dans les paramètres de votre machine virtuelle Vbox, aller à Réseaux, bouton Redirection de ports
Nom : SSH
Protocole : TCP
IP hôte : 127.0.0.1
Port hôte : 2222 (on pourrait choisir n'importe quel autre port mais comme on se connecte sur le port 22 en SSH, 2222 ca rappelle et ca ne risque pas d'être déjà utilisé)
IP invite : ip de la carte réseau de la machine virtuelle (faire un ifconfig dans le terminal)
Port invite : 22

en faisant ssh utilisateur@ipmachine -p 2222 (la syntaxe  ssh@127.0.0.1:2222 n'est pas valide) sur la machine hôte on accède en ssh à la machine virtuelle.
On peut se connecter en ssh via Git Bash et Putty sur Windows. Sur Linux et MacOS le terminal suffit.
vim /etc/ssh/ssdh_config
Options à modifier pour sécuriser le serveur
* port
* ip en écoute (ListenAddress). Attention, si l'ip change il ne sera plus possible d'accéder au serveur à distance
* permitrootlogin : no
Sauvegarder les modifs, et relancer ssh sur le serveur avec la commande service ssh restart

adduser utilisateur
su - utilisateur sudo
passwd (en root, permet de changer le mot de passe)


Créer une clé rsa en local :
ssh-keygen -t rsa -b 4096 -C "emailperso"

Ajouter la clé sur le serveur distant :
mkdir -m 700 .ssh
vim .ssh/authorized_keys, coller la clé dans le fichier et enregistrer
chmod 600 .ssh/authorized_keys
exit

Utiliser ssh-agent pour gérer automatiquement les clés sans devoir saisir la passphrase à chaque fois : https://github.com/noelno/dovelei/wiki/Git#cl%C3%A9s-ssh