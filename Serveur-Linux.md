# Installation

## Prérequis

* Linux Debian
* 1Go de ram, 20Go de disque dur

L'ip du VPS, le nom d'utilisateur (root) et le mdp sont envoyés par mail à l'inscription.
Connexion en ssh : root@ip_du_vps

# Bases

cd /home : chemin absolu
cd myfolder/mysub : chemin relatif
cd ../myfolder : remonte d'un cran
cd ./myfolder : chemin par-rapport au dossier courant

ls : list
ls -a : affiche les fichiers cachés
ls -la : verbeux + fichiers cachés (les attributs sont combinables)
ls -Ra : affiche aussi le contenu des sous-répertoires du dossier courant
ls -t : trie par date de modification
ls -F : ajoute un slash en fin de nom de répertoire (permet de les différencier des fichiers)

mkdir test : crée un répertoire nommé test dans le répertoire courant
rmdir test ou rm -r : supprime le dossier test, si vide
touch myfile : crée un fichier nommé myfile
rm myfile : supprime un fichier
rm -r test : supprime le dossier ou le fichier nommé test ainsi que son contenu dans le répertoire courant
rm -r / : attention, vide le serveur ! 
Vérifier la règle avec ls avant de lancer rm -r
mv monfichier ../mondossier : déplace le fichier à l'adresse 1 vers l'adresse 2
mv monfichier monfichierrenomme : renomme le fichier
cp monfichier monfichiercopie : copie mon fichier
ln -s monfichier monliensymbolique

13:00