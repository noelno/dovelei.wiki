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

## Création et suppression

`mkdir myfolder` : crée un répertoire nommé `myfolder` dans le répertoire courant  
`mkdir -p myfolder/mysubfolder` : crée mysubfolder mais aussi myfolder si celui-ci n'existe pas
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

`sudo usermod -g www-data dev` : rajoute l'utilisateur `www-data` (utilisateur apache par défaut) au groupe `dev`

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
* mode insertion : pour passer en mode insertion appuyer sur la touche `i`, échap pour quitter le mode  

## Installation

    sudo apt-get install vim   

## Configuration

Modifier le fichier de config `.vimrc`  

## Commandes

`:q!` : quitte vim sans enregistrer les modifications  
`:wq` : enregistre et quitte vim   

`\marecherche` puis Entrée : recherche un terme dans le document  
Pour rechercher un slash dans Vim, l'échapper avec un anti-slash   
`/%s/textearemplacer/textederemplacement` : rechercher/remplacer dans tout le document

`s` : efface la lettre à droite du curseur et passe en mode insertion  
`dd` : efface toute la ligne  
`c$` : efface tout du curseur à la fin de la ligne et passe en mode insertion  
`dw` : supprime le mot placé après le curseur
`0` : saut en début de ligne
`$` : saut en fin de ligne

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

SSH peut être utilisé pour accéder au serveur en SFTP (SFTP = "SSH FTP") avec Filezilla.

Attention : par défaut on a accès en SFTP aux mêmes répertoires qu'en CLI, c'est-à-dire à tout le serveur !


# Apache

## Installation

`sudo apt-get update` Met à jour le gestionnaire de paquets avant l'installation  
`sudo apt-get install apache2` Installe Apache  

Aller dans le navigateur saisir l'adresse IP ou l'adresse de l'hébergement vérifier que apache2 est bien installé 
 
 ## Configuration
 
 ### Principaux fichiers et dossiers
 
`/etc/apache2/apache2.conf` Fichier principal de configuration d'Apache   
`/etc/apache2/ports.conf` Configuration des ports d'écoute d'Apache   
`/etc/apache2/mods-available/` Dossier des mods disponibles  
`/etc/apache2/sites-available/` Dossier des sites / serveurs virtuels disponibles  
`/etc/apache2/mods-enabled/` Dossier des mods activés   
`/etc/apache2/sites-enabled/` Dossier des sites / serveurs virtuels activés  
`/etc/apache2/conf-enabled/` Dossier contenant d'autres paramètres de configuration (encodage, sécurité…)  
`/var/log/apache2` Dossier contenant les logs d'erreur (error.log et access.log) 

### Principales commandes

`sudo service apache2 start` Démarrer Apache   
`sudo service apache2 reload` Recharger Apache après un changement de configuration.  
S'il y a une erreur dans la configuration, c'est à ce moment qu'il y a un message d'erreur.  
`sudo apache2ctl configtest` Teste la configuration Apache et renvoie éventuellement un message d'erreur plus précis  
`sudo service apache2 status` Vérifie le statut d'Apache (s'il est activé ou non)  
`sudo service apache2 graceful-stop` Arrête Apache  
`sudo apache2ctl -S` affiche les détails des sites actifs  
`sudo a2enmod rewrite` Active le mod_rewrite  
`sudo a2ensite 001-monsupersite.conf` Active le site monsupersite   
`sudo a2dissite 000-default` Désactive le site  

### Configuration d'un site 

VirtualHost = Serveur virtuel.  
Apache permet de créer pour chaque site un serveur virtuel. En fonction de la requête utilisateur (url saisie), Apache sert le bon site.  
Grâce à ce système, des sites différents peuvent être servis sur la même adresse IP.
 
Les fichiers de configuration de chaque site sont dans le répertoire `/etc/apache2/sites-available/`.  

Pour créer un nouveau site il suffit de créer dans ce répertoire un nouveau fichier .conf contenant la configuration de ce site, par exemple `001-monsupersite.conf`.  
Par défaut il y a un site pré-installé : `000-default.conf`.

Exemple de configuration pour `/etc/apache2/sites-available/001-monsupersite.conf` :

	<VirtualHost *:80> 						# IP_d_ecoute:port_d_ecoute

		ServerAdmin contact@monsupersite.fr			# mail de l'admin serveur
		ServerName monsupersite.fr				# domaine du site
		ServerAlias www.monsupersite.fr				# domaine alternatif du site
		
		DocumentRoot /var/www/monsupersite			# répertoire du site sur le serveur
		
		<Directory /var/www/monsupersite>
			Options -Indexes +FollowSymLinks		# désactivation de l'option d'affichage de l'index of
			AllowOverride All				# permet la modification de la configuration avec des fichiers .htaccess
		</Directory>
		
		ErrorLog /home/utilisateur/logs/error.log		# répertoire d'enregistrement des logs
		
	</VirtualHost>

On active ensuite le site en créant un lien symbolique vers notre fichier 001-monsupersite.conf dans `/etc/apache2/sites-enabled/`, et en relançant Apache (`sudo service apache2 reload`). 
 
En saisissant l'adresse IP du serveur dans un navigateur, le site sur lequel on tombe est le premier des sites dans le dossier `/etc/apache2/sites-enabled/` dans l'ordre alphabétique.

#### Domaine du site

Les domaines doivent être configurés pour pointer vers l'ip du serveur.   
Si vous n'avez pas acheté de nom de domaine, utilisez le fichier `hosts` (`C:\Windows\System32\drivers\etc\hosts`) pour simuler le fonctionnement du domaine :

	92.80.123.13 monsupersite.fr
	
Apache fait une résolution du nom de domaine dans la requête utilisateur pour fournir le site qui correspond. 
À noter que le `ServerName` est optionnel, le site reste accessible par son IP.

#### Répertoire du site

Par défaut Apache n'a accès qu'au répertoire `/var/www` et à ses sous-répertoires. Si l'on veut stocker des sites ailleurs que dans ce répertoire, il existe au moins deux possibilités :

##### Whitelister un autre répertoire dans /etc/apache2/apache2.conf

Dans  `/etc/apache2/apache2.conf`, on peut configurer l'accès à n'importe quel répertoire du serveur.   
Exemple pour des sites rangés dans `www`, sous-répertoire de mon dossier utilisateur :

	<Directory /home/utilisateur/www/>
		Options -Indexes +FollowSymLinks	# liste le contenu des répertoires en l'absence d'un fichier index, permet de suivre les liens symboliques
		AllowOverride None			# interdit la surcharge des paramètres de configuration à l'aide de fichiers .htaccess
		Require all granted			# équivalent de Allow from all, tout le monde a accès au répertoire
	</Directory>

##### Créer un lien symbolique dans /var/www (recommandé)
	
Pour chaque site, créer un lien symbolique portant le nom du site dans `/var/www`.

	ln -s /home/utilisateur/www/monsupersite /var/www/monsupersite

Il suffira ensuite, dans la config du site en question, de déclarer comme `DocumentRoot` `/var/www/monsupersite`, et de ne pas désactiver l'option `FollowSymLinks`. 

#### Logs

Les tentatives d'accès au site interdites sont enregistrées dans `/var/log/apache2/error.log`.

Pour lire un log, privilégier la commande `tail` :   
`tail -n 30 /var/log/apache2/error.log` affiche les 30 dernières entrées du log  
`tail -f /var/log/apache2/error.log` garde le log ouvert et affiche les nouvelles entrées en direct

Deux options sont intéressantes à utiliser dans une directive `VirtualHost` : `CustomLog` et `LogLevel`.  
`CustomLog` permet de générer des logs supplémentaires à partir de règles précises sur ce que celui-ci doit contenir.  
`LogLevel` permet de spécifier pour chaque log le degré de verbosité de celui-ci.

Prévoir un système de rotation des logs pour que ceux-ci ne deviennent pas trop lourds avec le temps.

#### Réecriture 

Activer `mod_rewrite` : `sudo a2enmod rewrite`.

Il est conseillé de configurer la réecriture d'url dans le fichier de configuration du site plutôt que dans un fichier `.htaccess`. 

Exemple de configuration :

	RewriteEngine On
	RewriteCond %{HTTP_HOST} ^monsupersite.fr$ [NC]			# si le domaine est monsupersite.fr…
	RewriteRule ^(.*)$ http://www.monsupersite.fr/$1 [R=301,L]	# le rediriger vers www.monsupersite.fr

### Désactivation d'un site

Le plus simple pour désactiver un site est de retirer son lien symbolique dans `/etc/apache2/sites-enabled/`. (ou de lancer `sudo a2dissite 000-default`, qui va lui-même supprimer le lien)

Il est aussi possible de garder le site activé, mais de commenter dans son .conf le `DocumentRoot`, les logs (`ErrorLog`, `CustomLog` et `LogLevel`), et de mettre en place une redirection vers un des sites restants :

	Redirect 301 / http://mondeuxiemesupersite.fr
	
Si vous avez utilisé le fichier `hosts` de votre ordinateur, pensez à retirer le nom de domaine du fichier. 

## PHP

`apt-cache search mod-php` pour rechercher une version de PHP  
`sudo apt-get install libapache2-mod-php php` installe php et le module PHP  

# Nginx

Prononcer « Engine-x » (enjaïn-ex)  
Intérêt par-rapport à Apache : sa scalabilité (s'adapte aux montées en charge)  
Ne prend pas en charge les .htaccess, mais des outils en ligne permettent de convertir nos .htaccess en .conf nginx  

## Installation

`apt-cache search nginx` Vérifie si nginx est dans la liste des dépôts d'apt
`apt-get install nginx` Installe la dernière version de nginx

Pour installer une version plus récente :

`wget http://nginx.org/keys/nginx_signing.key` Télécharge la clé PGP dans le dossier courant
`sudo apt-key add nginx_signing.key` Enregistre la clé

Éditer la liste de dépôt : ajouter à la fin du fichier `/etc/apt/sources.list` ou dans un nouveau fichier `etc/apt/sources.list.d/nginx.list`

	deb http://nginx.org/packages/debian/ stretch nginx		# remplacer stretch par le nom de la distribution Debian utilisée
	deb-src http://nginx.org/packages/debian/ stretch nginx 

`apt-get update` : met à jour la liste des packages disponibles

## Démarrage

Si vous avez déjà Apache, pensez à le désactiver avant de démarrer nginx : `sudo service apache2 status` pour vérifier s'il est activé, `sudo service apache2 stop` pour l'éteindre  
Démarrer nginx : `sudo nginx`  
Aller sur l'ip serveur regarder si la page par défaut de nginx s'affiche.

## Configuration

`/etc/nginx/nginx.conf` Fichier de configuration général  
`/etc/nginx/conf.d` Dossier des fichiers de configurations par sites  
À noter que lorsque nginx est téléchargé à partir du dépôt par défaut, les fichiers de config des sites ne sont pas dans `conf.d` mais dans `/etc/nginx/sites-available` et `sites-enabled` comme pour Apache

### Créer un nouveau site 

Créer un nouveau fichier de config dans le répertoire des sites : `sudo vim /etc/nginx/conf.d/monsupersite` ou `sudo vim /etc/nginx/sites-available/monsupersite` en fonction du type d'installation.


	server{
		listen 			80;
		server_name 	www.monsupersite.fr;
		
		location / {
			root 	/usr/share/nginx/html;			# racine des fichiers
			index index.html index.htm;			# fichier d'index
			try_files $uri $uri/ $uri.html =404 		# quand l'utilisateur demande une ressource, cherche un fichier dont le nom correspond, puis un dossier, puis un fichier .html, puis la page 404
			autoindex on 					# active l'index of
		}
		
		error_page 500 502 503 504 /50x.html;  # en cas d'erreur 500, 501, 503 ou 504, afficher la page 50x.
		error_page 404 /404.html;
		error_log /home/utilisateur/logs/error_log
		access_log /home/utilisateur/logs/access_log
		
		location = /50x.html {			# récupère le fichier 50x.html dans /usr/share/nginx/html
			root 	/usr/share/nginx/html;
		}
		location - /\. {			# désactive l'accès aux fichiers qui commencent par un point
			deny all;						
			access_log off;			# n'inscrit pas la tentative d'accès dans le log (perso je le laisserais…)
			log_not_found off;		# n'inscrit pas la tentative d'accès à un fichier inexistant dans le log (je le laisserais aussi…)
		}
		rewrite ^/logo$ /img/logo.png last;     # /logo pointe sur /img/logo.png
	}
	server{
		listen 			80;
		server_name  monsupersite.fr;
		return 301 http://www.monsupersite.fr$request_url
	}
	
Attention aux points-virgules !

`sudo service nginx restart` pour que la nouvelle configuration soit prise en compte.  
`sudo nginx -t` teste la configuration


tar -cvf nom_archive.tar nom_dossier/ // permet de faire une archive .tar à partir d'un dossier  
tar -xvf tutoriels.tar // Décompresse l'archive tar à son emplacement  
