#Nommage des entités

DO
 * donner des noms explicites aux variables, non abrégés et prononçables, reflétant précisément ce qu'il y a dedans. Ne pas hésiter à donner de longs intitulés si nécessaire.
 * réserver les noms de variables courts aux tout petits scopes. Plus la variable est globale, plus elle doit être facile à distinguer.
 * dans les comparaisons ou les indices de tableau, remplacer les valeurs numériques par des constantes ou variables aux noms explicites. Faire un « remplacer tout » devient beaucoup plus facile.
 * dans le cas de classes, les comparaisons peuvent être déléguées à des méthodes au nom explicite, par exemple le prédicat `flaggedCells.isFlagged()` se contente de retourner le résultat d'une comparaison d'une propriété de l'objet.
 * le nom d'une classe est un nom commun ou un groupe nominal. Il indique ce que l'objet est, pas ce qu'il fait.
 * le nom d'une méthode contient un verbe. Il indique ce que la méthode fait.
 * préfixer les accesseurs, les mutateurs et les prédicats respectivement par `get`, `set` et `is`.
 * si vous utilisez le Factory Pattern, nommez votre méthode statique de factory avec un nom qui explicite le rôle de l'argument passé. (`new HondaCar = carFactory::fromBrand( "Honda" )` )
 On aurait pu nommer `fromBrand()` `getCarFromBrand()` mais on serait tombé dans l'écueil du préfixage inutile, étant donné qu'on attend de toutes les méthodes de factory qu'elles nous retournent une instance de classe vu que c'est son rôle en tant que factory.
 * se restreindre à un mot par concept : pour les méthodes de récupération de données, utiliser le préfixe `get` OU `fetch` mais jamais les deux (sauf s'il a été clairement été établi que les deux ont un sens différent).
 * utiliser des termes techniques que tous les développeurs comprennent, par exemple le nom du design pattern utilisé (`class TrucmucheFactory`), le type d'algorithme de tri mis en place, des termes mathématiques…  
   A défaut, utiliser le jargon du cœur de métier ciblé.
 * encapsuler dans une classe les variables qui "vont ensemble" : par exemple `$player.name` et `$player.score` sont plus parlants que `$name` et `$score`.
 * n'ayez pas peur de renommer une entité mal nommée parce que vous craignez de désorienter les autres développeurs. La plupart du temps les développeurs ne se rappellent pas du nom des entités avant d'avoir remis le nez dans leur code.

 
DON'T
 * utiliser un mot-clé du langage dans le nom des entités (confusant). 
   Même si votre variable est un tableau, évitez de l'appeler `$arrayTrucmuche` (notation hongroise), c'est redondant et crée le risque de se retrouver avec des variables doublons (en l'occurence `$trucmuche` et `$arrayTrucmuche`).
 * donner aux variables des noms se ressemblant trop, surtout si le nom est long (risque de confondre les deux en lisant vite).
 * les noms où certains caractères peuvent prêter à confusion (0 et O, l et I) et dont le sens ne permet pas de deviner tout de suite le caractère.
 * les noms à l'arrache et/ou qui n'ont pas de sens (par exemple en reprenant le même nom en y accolant un "2" ou en l'orthographiant différemment), parce que le nom que l'on voulait utiliser existait déjà.
 * utiliser des mots "bruits" comme "data", "quantite", "info" : `customerInfo` ou `customerData` peuvent être réduits à `customer`. En se tenant à cette règle on évitera les noms doublons.
 * préfixer les variables relevant de certaines catégories, par exemple les paramètres d'une méthode ("the_"  comme "the_name"), pour les variables locales ("a_" comme "a_name") ou pour les champs d'un objet ("_"). Les IDE modernes vous permettent de le savoir sans avoir besoin de préfixe. 
 * les noms issus d'une private joke, de références culturelles, d'argot etc…
 * utiliser les mêmes noms de méthode d'une classe à une autre alors que celles-ci n'effectuent en réalité pas le même type de traitement.