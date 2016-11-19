# Vocabulaire
En CSS on apprend assez rapidement que les éléments prennent leur dimension par-rapport à leur élément bloc parent. La définition exacte serait plutôt que ces éléments prennent leur dimension par-rapport à leur premier ancêtre ayant un **contexte de formatage bloc**. La différence étant que ce n'est pas l'élément lui-même qui est de niveau bloc mais son mode de rendu. 

En effet en HTML4 on avait deux catégories d'éléments : les éléments de **niveau inline** (éléments pouvant apparaître dans un flux de texte, par exemple `<b>`, `<i>`, `<img>`...) et les éléments de **niveau block**.  
En CSS on a des modes de rendu qui pour la plupart peuvent être regroupés dans deux catégories : les **rendus block** et assimilés, et les **rendus inline** et assimilés. Ces modes de rendus créent un **contexte de formatage**, dans lequel les éléments enfants viennent s'inscrire d'une façon différente si ce contexte est de type bloc ou de type inline.

Avant HTML5 il était donc courant de faire le raccourci suivant :   

Eléments “block” (_block level_) => rendu de type block => contexte de formatage block  
Eléments “inline” (_inline level_) => rendu de type inline => contexte de formatage inline

Mais c'était uniquement vrai par défaut, tant que l'on ne modifiait pas les valeurs des propriétés `display`, `float`, `position` et `overflow` ciblant ces éléments. 

Aujourd'hui en HTML5 le modèle "Elements blocs" et "Elements inline" n'est plus appliqué (cf. [[Organisation des éléments|Organisation-des-éléments]]), ce qui évite désormais la confusion niveau et mode de rendu, et s'inscrit dans le principe de la séparation du contenu (HTML) et de la présentation (CSS).

# Générer un contexte de formatage bloc

Un contexte de formatage est crée par l'utilisation de certaines valeurs de
_display_ sur le bloc parent : `inline-block`, `table-cell`, `table-caption`, `table` (indirectement via création d’un élément anonyme `table-cell`), mais pas `block` contrairement à ce que l'on pourrait penser.


n'est pas la seule propriété pouvant créer un contexte de formatage spécifique :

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