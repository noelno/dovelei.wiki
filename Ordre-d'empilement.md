#Empilement
Dans le code HTML il arrive bien souvent que des éléments se superposent. On parle d'**empilement** des éléments. Ces éléments s'affichent selon un ordre bien défini, généralement de la racine `<html>` aux descendants.  

Le bas de la pile est le plus éloigné de l'utilisateur, juste avant le fond (**canvas**). Le haut de la pile est la plus en avant. Plus la valeur de l'indice z d'un élément est élevée, plus l'élément est en haut de la pile. 
 
L'ordre d'empilement des éléments est défini dans les spécifications. Pour chaque élément s'affiche d'abord sa couleur d'arrière-plan (`background-color`), puis son image d'arrière-plan (`background-image`) et enfin ses bordures. Dans le cas des éléments de rendu `table`, s'affiche dans l'ordre le fond du `table`, puis celui des table-column-group`, des `table-column`, des `table-row-group`, des `table-row` et des `table-cell` (de la racine aux enfants), et à la fin les bordures de `table`.

##Ordre d'empilement
Tout élément dans un contexte d'empilement s'affiche dans cet ordre (fond puis bordures):
### I. Element racine (`<html>`)
### II. Elements de rendu `block`, `table` ou `list-item`
### III. Elements positionnés (display différent de `static`) possédant des z-index négatifs, 
dans l'ordre de la valeur du `z-index`, puis dans l'ordre naturel du DOM.
### IV. Elements blocs enfants d'un autre bloc que `<html>` et non positionnés
même ordre que pour "Elements bloc"
### V. Elements flottants enfants d'un autre bloc que `<html>` et non positionnés
dans l'ordre de la valeur du `z-index`, puis dans l'ordre naturel du DOM.
### VI. Elements en ligne générant un contexte d'empilement
1. Pour chaque enfant, dans l'ordre du DOM
  2. Le `background-color` de cet élément
  2. Le `background-image` de cet élément
  2. Les bordures de cet élément
  2. Et pour chaque enfant de cet élément : 
    * si cet élément parent a un mode de rendu `inline` : 
        * si cet enfant est un nœud texte : 
           1. Le souligné
           1. Le surligné
           1. Le texte lui-même
           1. Les lignes au travers (barré)
        * sinon, revenir au début de ce paragraphe VI pour traiter ces éléments enfant en ligne
    * si cet élément parent a un mode de rendu `inline-block` ou `inline-table` : revenir au début de ce paragraphe VI pour traiter ces éléments enfant
    * si cet élément est en ligne et embarqué (par exemple `<img>`) : le contenu embarqué
  2. Et en option, l'outline de l'élément. 

### VII. Éléments positionnés avec un `z-index` valant auto ou 0
Dans l'ordre du DOM
* Si z-index vaut auto, ses descendants se comportent comme s'ils étaient dans un contexte d'empilement (VIII). S'il y a réellement un contexte d'empilement dans sa descendance, l'élément racine reste le véritable élément ayant crée le contexte et pas l'élément z-index: auto
* 

### VIII. Contextes d'empilement
1. Éléments avec des z-index supérieurs ou égaux à 1
  2. Background-color, -image et bordure de cet élément racine
  2. Elements enfants positionnés avec un z-index négatif
  2. Elements enfants non positionnés
  2. Elements enfants positionnés avec un z-index auto
  2. Elements enfants positionnés avec un z-index positionnés
1. Éléments dans l'ordre du DOM 
  2. Mêmes règles qu'au-dessus