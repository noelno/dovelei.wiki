# Grunt ?

Grunt est un task runner en Javascript : il permet de créer une liste de tâches et les exécuter séquentiellement.

Par exemple il permet de : 
* linter son code source
* concaténer et minifier des feuilles de script ou de style
* autoprexifer certaines propriétés CSS
* commiter automatiquement
* automatiser l'incrémentation des numéros de version des assets
* lancer les tests unitaires

# Utilisation

## Installation 
(nécessite d’installer node.js)

   npm install -g grunt-cli

## Nouveau package.json
`npm init` (dans le dossier de travail)

## Ajouter une dépendance dans package.json
    npm install grunt --save-dev
Penser à ajouter le répertoire node_modules à gitignore

## Écrire les tâches
Créer un fichier gruntfile.js à la racine du projet, et y écrire :

    module.exports = function(grunt){
       
    }

Pour exécuter une tâche, il faut d'abord installer le plugin qui permet de réaliser cette tache.

## Installer des plugins
cf. https://gruntjs.com/plugins pour chercher un plugin.
Les instructions d'installation sont sur la page de présentation de chaque plugin. Par exemple le plugin grunt-contrib-concat permet de concaténer des feuilles. Pour l'installer on lance en ligne de commande : 

   npm install grunt-contrib-concat --save-dev

Le plugin sera ajouté aux dépendances.

Ajouter la configuration du plugin dans gruntfile.js.
exemple pour le plugin concat :

module.exports = function(grunt){
    
    // Project configuration. 
    grunt.initConfig({
        
      concat: {
        dist: {
          src: ['lib/js/*.js'],
          dest: 'lib/js/min.js'
        }
      }
      
    });
    grunt.loadNpmTasks('grunt-contrib-concat');
   //plutôt que de charger chaque tâche une par une, on peut utiliser le plugin load-grunt-task
    
}
lancer la tache grunt concat:dist (ou grunt concat)

Regrouper différentes tâches en une seule.
grunt.registerTask(‘default’, [‘concat’, ‘uglify’]);

puis lancer juste la commande grunt, ce qui lancera la tâche default

Pour fouiller dans tous les dossiers : **
Pour ignorer une source : !chemin/de/la/source.js

js hint : vérifie la validité du js (15mn)
uglify: concatene et minifie js
cssmin : minifie le css

sur angular, ajouter l’option mangle:false pour empêcher le renommage des noms de fonction par uglify au moment de la concaténation.