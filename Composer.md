* Générer un nouveau fichier de config (composer.json) : `composer init`
* Installer les dépendances : `composer install`, puis lier la page au fichier vendor autoload
* Actualiser les dépendances : `composer update`, puis `composer install`
* Utiliser l'autoloader de composer avec ses propres classes : à rajouter dans le fichier composer.json

      "autoload": {
            "psr-4" : {"App\\" : "App"}
       }

Ici les classes du namespace App (à gauche) seront récupérées dans le répertoire App (à droite)

* Penser à ajouter le dossier Vendor à .gitignore