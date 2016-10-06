### block
- les uns au-dessus des autres
- par défaut, occupe 100% de la largeur du bloc parent, mais peut être dimensionné

### inline
- les uns à la suite des autres
- occupe la place prise par son contenu, et ne peut être dimensionné ou positionné.
- marges latérales applicables

### inline-block (input, select)
- comme les éléments inline : les uns à la suite des autres, occupe la place prise par son contenu
- comme les éléments block : peut être dimensionné

## Listes

### list-item (li)
- rendu de type block
- bénéficie des propriétés CSS list-*

## Modèle tabulaire

### table et table-inline (table)
- table : rendu de type block 
- table-inline : rendu de type inline

### table-cell (td, th)
Comme inline-block : les uns à la suite des autres, occupe la place prise par son contenu, peut être dimensionné
Le bloc ne conserve pas sa largeur (width) si la fenêtre se réduit, il reste coûte que coûte dans le bloc parent  
La hauteur, si elle n'est pas spécifiée, est déterminée par la taille de la cellule la plus remplie.

#### La propriété table-layout
Table-layout calcule la largeur des blocs enfants ayant pour rendu table-cell. 
Par défaut les blocs contenant le plus de contenu sont plus larges.
Si auto, la largeur du bloc dépend par ordre de priorité :
+ du contenu, même si sa largeur est plus élevée que celle spécifiée pour l'élément ou son parent
+ de la largeur de l'élément parent si elle est spécifiée
+ puis de la largeur de l'élément lui-même si elle est spécifiée
Si fixed, la largeur du bloc dépend par ordre de priorité :
+ de la largeur de l'élément parent si elle est spécifiée (dans ce cas le contenu déborde du bloc)
+ du contenu, si sa largeur est plus élevée que celle spécifiée pour l'élément ou son parent
+ puis de la largeur de l'élément lui-même si elle est spécifiée

Autres remarques :  
+ Pas de marge externe
+ `vertical-align` aligne son contenu

### table-row (tr)
S’affiche comme une rangée de cellules

### table-row-group (tbody), table-header-group (thead), table-footer-group (tfoot) 
S’affiche comme une rangée de cellules.
table-header-group s'affiche au-dessus des autres rangées
table-header-group s'affiche sous les autres rangées

### table-column (col)
Représente une colonne de cellules.

### table-column-group (col)
Représente un groupe de colonnes.

### table-caption (caption)
Représente une légende de tableau.

Un mode de rendu n'étant pas affecté obligatoirement à un ou plusieurs éléments, il est tout à fait possible de "détourner" l'usage d'un mode de rendu du modèle tabulaire pour pouvoir se servir de propriétés CSS réservées à ce mode : par exemple conférer à des `<div>` un rendu `list-item` pour pouvoir leur attribuer un style de puces, ou un rendu `table-cell` pour pouvoir centrer verticalement du texte, construire un menu... 

## Sources
http://stackoverflow.com/a/15940240
http://www.alsacreations.com/tuto/lire/1523-le-modele-tabulaire-en-css.html  
http://codepen.io/CreativeJuiz/pen/eBIdx - un exemple d'application du modèle tabulaire sur des pseudo-éléments