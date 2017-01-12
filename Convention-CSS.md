Convention perso inspirée de nombreuses méthodes populaires.

# Fichiers
* En dessous de 500 lignes environ : un fichier CSS unique
* + de 500 lignes : fractionnement des fichiers CSS, ensuite importés et minifiés en un seul fichier
    * les styles de base :
        * un **reset** customisé (ex : [normalize.css](https://necolas.github.io/normalize.css/) ou [reset.css](http://meyerweb.com/eric/tools/css/reset/)) + éventuel reset des éléments d'interaction
        * les styles **globaux** (modèle de boîte, texte - polices, icônes, titraille et principaux éléments éditoriaux - et éléments embarqués courants).   
Cf. la section base du framework [Knacss](https://github.com/alsacreations/KNACSS/blob/master/css/knacss-unminified.css#L392) ou la base éditoriale de la [méthodologie Daisy](http://daisy.tetue.net/#edito)
        * _(optionnel)_ un fichier de classes **utilitaires** (ex : [clear.css](https://github.com/tetue/tinytypo/blob/master/css/clear.css))
    * la structure : 
        * 
        * 



* _(optionnel)_ un style d'**impression** print.css