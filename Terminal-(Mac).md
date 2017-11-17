# Installer un exécutable
* dans le dossier `/usr/local/bin`

# Télécharger un exécutable
Se placer dans le bon répertoire (`cd /usr/local/bin`) et lancer le téléchargement 

    curl "https://phar.phpunit.de/phpunit-6.0.phar" -o "outfile"

# Rechercher un processus

    lsof -i :PORT_NUMBER // pour vérifier si le port est pris, et par quel processus
    kill -9 <PID> // pour tuer le processus
    kill -9 $(lsof -t -i :1337) // extrait le PID écoutant le port 1337 et le tue