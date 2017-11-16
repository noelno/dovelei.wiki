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

Chaque trigramme peut contenir les permissions suivantes : read (r), write (w) et execute (x). En octal : read = 4, write = 2, execute = 1.  
`execute` pour un directory : droit d'accès au contenu du dossier.  

Exemple : `drwxr-xr-x` autorise l'utilisateur propriétaire à lire, écrire et exécuter le dossier, et aux autres (groupe et reste du monde) à lire et à accéder au contenu du dossier.  

La commande `chmod` permet de changer les permissions du fichier ou du dossier pour les autres (**o** pour others), le groupe (**g** pour group), tout le monde (**a** pour all), ou l'utilisateur propriétaire (**u** pour user)

`chmod g+w fichier` (ou `dossier`): le groupe a le droit de modifier le fichier/dossier  
`chmod g-w fichier` : le groupe n'a plus le droit de modifier le fichier

`chmod` accepte aussi les permissions en octal :   
`chmod 755` fichier équivaut à `-rwxr-xr-x`  
`chmod -R 755 dossier` : récursif, applique la modification au contenu  
`chown john:doe` : le propriétaire devient john et le groupe devient doe  
`chown :doe` : change juste le groupe à doe  
`chown john` : change juste le propriétaire à john  

# Architecture

`/bin` et `/sbin` : contient les programmes  
`/sbin/ifconfig` : config réseau de la machine  
`/etc` : toutes les configurations des programmes  
`/media` : périphériques connectés à l'ordinateur  
`/mtn` : point de montage (?)  
`/root` : dossier home de l'utilisateur `root`  
`/var/log` : log  
`/home` : dossier des utilisateurs  

# Installation et mises à jour

`sudo -s` : super admin  
`sudo apt-get update` : actualise l'annuaire des packages disponibles  
`sudo apt-get upgrade` : met à jour la distribution Linux  
`sudo apt-get install htop` : installe le programme `htop`  
`sudo nano /etc/apt/sources.list` : affiche le fichier contenant la liste des dépôts accessibles par apt-get.   
L'adresse **absolue** du fichier est obligatoire pour nano, vim…   
La touche `^` indiquée dans les raccourcis de nano correspond à la touche `ctrl`   
`sudo !!` : relance la commande précédente en `sudo`  

# Vi(m)
Intérêt par-rapport à nano : les nombreux raccourcis.  

Deux modes : 
* mode navigation : utiliser les flèches pour déplacer le curseur  
* mode insertion : pour passer en mode insertion appuyer sur la touche i, échap pour quitter  

`:wq` : quitte vi   
`sudo apt-get install vim`   
`.vimrc` pour configurer vim   

## Utilisateur

`adduser utilisateur` : crée un nouvel utilisateur  
`su - utilisateur sudo` : ouvre une nouvelle session avec l'utilisateur   
`passwd` : permet de changer le mot de passe de l'utilisateur courant  
`sudovi` : ouvre avec nano le fichier `sudoers.tmp` pour accorder les droits root à un utilisateur  

## SSH

### Installation
Par défaut les VPS OVH ont forcément `ssh` d'installé (sinon on ne pourrait pas y accéder à distance).

Pour l'installer sur les Linux locaux (par exemple machine virtuelle VirtualBox) : `sudo apt-get install ssh`

Dans les paramètres de votre machine virtuelle VirtualBox, aller à Réseaux, bouton Redirection de ports, et saisir les paramètres suivants : 
* Nom : SSH
* Protocole : TCP
* IP hôte : 127.0.0.1
* Port hôte : 2222 (on pourrait choisir n'importe quel autre port mais comme on se connecte sur le port 22 en SSH, 2222 ca rappelle et ça ne risque pas d'être déjà utilisé)
* IP invite : ip de la carte réseau de la machine virtuelle (faire un `ifconfig` dans le terminal)
Port invite : 22

en faisant `ssh utilisateur@ipmachine -p 2222` (la syntaxe `ssh@127.0.0.1:2222` n'est pas valide) sur la machine hôte on accède en ssh à la machine virtuelle.

On peut se connecter en ssh via Git Bash et Putty sur Windows. Sur Linux et MacOS le terminal suffit.

### Sécurisation

Options à modifier pour sécuriser le serveur dans le fichier de configuration `sshd_config` :  
`vim /etc/ssh/ssdh_config`  

* `port` : spécifier un autre port que le port par défaut.
* `permitrootlogin : no` (créer un autre compte avec les droits `sudo` avant !)
* `PasswordAuthentification : no` (configurer un accès par clé ssh avant !)

Sauvegarder les modifs dans le fichier, et relancer `ssh` sur le serveur avec la commande `service ssh restart`.

Il est possible de se connecter en SSH sans mot de passe, grâce à une clé ssh : 

**Créer une clé rsa en local**

```
cd ~/.ssh
ssh-keygen -t rsa -b 4096 -C "emailperso"
```
Mémorisez la passphrase si vous décidez d'en utiliser une.  
Si vous décidez d'utiliser un autre nom que id_rsa pour votre clé, configurez ssh-agent avec un fichier `.ssh/config` : https://github.com/noelno/dovelei/wiki/Git#cl%C3%A9s-ssh

**Ajouter la clé sur le serveur distant**, dans un nouveau dossier `.ssh` placé à la racine du dossier de l'utilisateur courant.

```
mkdir -m 700 .ssh
vim .ssh/authorized_keys
````

Coller la clé dans le fichier `authorized_keys` distant et enregistrer.  
Changer les permissions de ce fichier pour que ssh l'accepte
```
chmod 600 .ssh/authorized_keys
```
Quittez la connexion, puis essayez de vous reconnecter. Si l'installation a réussi, aucun mot de passe utilisateur ne sera demandé au moment de la connexion `ssh`.

Restreindre la connexion à certaines adresses ip : https://debian-administration.org/article/87/Keeping_SSH_access_secure

# Apache

Installer Apache  
`sudo apt-get update`  
`sudo apt-get install apache2`  
aller dans le navigateur saisir l'adresse ip ou l'adresse de l'hébergement vérifier que apache2 est bien installé  
Recherche avec vim : \marecherche, puis Entrée  
/etc/apache2/apache2.conf | Fichier principal de configuration d'Apache
/etc/apache2/ports.conf | Configuration des ports d'écoute d'Apache
/etc/apache2/mods-enabled/ | Fichiers de configuration des mods
/etc/apache2/sites-enabled/ | Fichiers de configuration de VirtualHost
/etc/apache2/conf-enabled/ | Fichiers de configuration supplémentaires

000-default.conf | Fichier de configuration d'un site (dans sites-available)
Cette configuration est chargée en premier (ordre alphabétique)
VirtualHost = Serveur virtuel. Apache permet de créer pour chaque site un serveur virtuel.
Directive <VirtualHost IP_d_ecoute:port_d_ecoute>

* ServerAdmin : mail de l'administrateur serveur, affiché en cas d'erreur.
* DocumentRoot : chemin du répertoire du site sur le serveur. par défaut /var/www/html
* ErrorLog et CustomLog : configuration des logs (chemin d'accès, niveau d'importance des erreurs…)
par défaut dans /var/log/apache2
Par défaut Apache n'a pas accès à tous les répertoires du serveur, il faut les whitelister dans /etc/apache2/apache2.conf
Dans ce fichier, pour chaque répertoire autorisé, on peut configurer l'accès :
<Directory /usr/www/>
	Options Indexes FollowSymLinks		# liste le contenu des répertoires en l'absence d'un fichier index, permet de suivre les liens symboliques
	AllowOverride None						# interdit la surcharge des paramètres de configuration à l'aide de fichiers .htaccess
	Require all granted						# équivalent de Allow from all, tout le monde a accès au répertoire
</Directory>

Les tentatives d'accès au site interdites sont enregistrées dans /var/log/apache2/error.log
sudo service apache2 reload après avoir modifié un fichier de config
pour lire un log, utiliser la commande tail
tail -n 30 /var/log/apache2
vim 
* qq : efface toute la ligne
* c$ : efface tout du curseur à la fin de la ligne