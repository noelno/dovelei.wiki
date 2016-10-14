Pense-bête tiré de : 
http://www.alsacreations.com/astuce/lire/1543-le-contexte-de-formatage-block-en-css.html

Eléments “block” (block level) = rendu de type block => sont inscrits dans un contexte de formatage block  
Eléments “inline” (inline level) = rendu de type inline => sont inscrits dans un contexte de formatage inline

Le **contexte de formatage** de bloc est généré lorsqu'au moins une des propriétés suivantes est appliquée au bloc parent :

    float: left ou float: right
    position : absolute
    position : fixed (ajouté dans les specs CSS3)
    display : inline-block
    display : table-cell
    display : table-caption
    display : table (indirectement via création d’un élément anonyme table-cell)
    overflow : hidden
    overflow : scroll
    overflow : auto

(et flexbox)  
Ce bloc peut alors contenir des flottants et s'afficher sans s’écouler autour des flottants, ce qui est fort pratique pour créer un layout à colonne sans recourir à un clearfix. 

Il permet aussi d'annuler la **fusion des marges**, phénomène qui se produit lorsque deux blocs l'un au-dessus de l'autre ont leur marge adjacente ([exemple 1](https://jsfiddle.net/noelno/bdn7huw6/)), ou lorsque deux blocs imbriqués l'un dans l'autre ont leur marge supérieure (`margin-top`) adjacente ([exemple 2](https://jsfiddle.net/noelno/9khzk3qf/)). 

Il suffit d'attribuer au bloc suivant une de ces propriétés :

`display : inline-block` => le bloc suivant le bloc flottant prend la largeur de son contenu et se place soit en-dessous, soit à côté du flottant selon la place restante.  
Quand il y a beaucoup de contenu, il n'est pas nécessaire de fixer la largeur du bloc suivant.

`display : table-cell` => comme inline-block, sauf que si vous spécifiez une largeur plus grande que l'espace disponible, le bloc ne sortira pas du cadre contrairement à inline-block. (il est limité à la largeur de l'élément anonyme table, cf. Mode de rends CSS.)

`display : table-caption` => le bloc suivant le bloc flottant prend la largeur la plus réduite possible et se place soit en dessous, soit à côté du flottant selon la place restante. Préciser une largeur.

`display : table` => comme inline-block

`overflow : hidden ou auto` => le bloc suivant le flottant se place à côté et prend la place restante en largeur

Exemple : http://codepen.io/raphaelgoetter/full/bFqfI/

##Sources
* http://www.alsacreations.com/astuce/lire/1543-le-contexte-de-formatage-block-en-css.html
* http://www.alsacreations.com/article/lire/7-depassement-flottants-css.html
* https://www.w3.org/TR/CSS2/visudet.html#containing-block-details
* https://developer.mozilla.org/fr/docs/Web/Guide/CSS/Visual_formatting_model
* http://iamvdo.me/blog/ce-que-vous-avez-toujours-voulu-savoir-sur-css#le-containing-block