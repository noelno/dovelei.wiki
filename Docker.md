# Installation
Pas la peine d'essayer d'installer "Docker for Windows" sur un vieux PC, il faut un processeur compatible avec la virtualisation et Hyper V, sinon vous aurez [ce message](http://stackoverflow.com/questions/39684974/docker-for-windows-error-hardware-assisted-virtualization-and-data-execution-p) en boucle et ce même si vous activez bien la virtualisation et réinstallez Hyper V. 

Installez "[Docker Toolbox](https://www.docker.com/products/docker-toolbox)", Kitematic est facultatif. Si vous devez installer VirtualBox, vérifiez qu'il s'agit bien de la dernière version.

# Commandes

* `docker version` pour vérifier que l'installation s'est bien déroulée.
* `docker run nom-de-l-image` pour charger une image dans le conteneur en cours d'utilisation.
* `docker images` pour voir la liste des images.
* `docker ps` pour afficher la liste des conteneurs actifs. Ajouter le paramètre `-a` pour afficher aussi les inactifs.

# Recettes

    FROM docker/whalesay:latest
    RUN apt-get -y update && apt-get install -y fortunes
    CMD /usr/games/fortune -a | cowsay

Charge l'image `whalesay`, lui ajoute un programme `fortunes`, lance la commande `fortune` (qui génère une prédiction) et envoie la sortie de `fortune` à la commande `cowsay`.

Cette recette doit être enregistrée dans un fichier appelé `dockerfile`. Elle permet, grâce à la commande `docker build -t docker-whale .` de construire une image appelée `docker-whale`. Le paramètre `-t` attribue un tag à cette nouvelle image, et le point indique que build doit chercher le fichier `dockerfile` dans le répertoire courant.

# Gitlab

Se placer dans le dossier cible ( par exemple `cd Sites/gitlab`) et saisir la commande suivante pour télécharger le fichier `docker-compose.yml` :

    curl "https://raw.githubusercontent.com/sameersbn/docker-gitlab/master/docker-compose.yml" -o "outfile"

(on préfèrera ce conteneur au conteneur officiel car il s'installe beaucoup plus simplement. Cf. [https://github.com/sameersbn/docker-gitlab](https://github.com/sameersbn/docker-gitlab) pour la documentation complète)

Editer le fichier en ajoutant les trois clés secrètes GITLAB_SECRETS_DB_KEY_BASE, GITLAB_SECRETS_SECRET_KEY_BASE et GITLAB_SECRETS_OTP_KEY_BASE. Ces clés doivent faire 64 caractères et peuvent être générées sur [https://8-p.info/pwgen/](https://8-p.info/pwgen/).  

Editer les points de montage utilisés par Redis, Postgresql et gitlab pour qu'ils correspondent à un vrai chemin sur votre ordinateur. (peut nécessiter d'accéder aux préférences Docker pour autoriser l'accès au répertoire) : 

      volumes:
        - /Users/'whoami'/sites/gitlab/redis:/var/lib/redis:Z

Puis lancer `docker-compose up` pour télécharger le container.

Une fois l'installation terminée, accéder à l'url http://localhost:10080 (par défaut si vous n'avez pas changé le port).  
Pour interrompre gracieusement gitlab, faire Ctrl + C dans la console.