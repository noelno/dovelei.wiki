#Ordre d'empilement
Dans le code HTML il arrive souvent que des éléments se superposent. On parle d'**empilement** des éléments. Ces éléments s'affichent selon un ordre bien défini, généralement de la racine du DOM aux ramifications.  
Le bas de la pile est le plus éloigné de l'utilisateur, juste avant le fond : c'est le **canvas**.  
Le haut de la pile est la plus en avant.  
Plus la valeur de l'indice z est élevée, plus l'élément est en haut de la pile.  
L'ordre d'empilement des éléments est défini dans les spécifications. De bas en haut :

### I. Element racine (`<html>`)
1. Le background-color de `<html>`
1. Le background-image de `<html>`

### II. Elements bloc (excepté `<html>`)
1. Le background-color de tout élément de rendu `block`, `table` ou `list-item`
1. Le background-image de tout élément de rendu `block`, `table` ou `list-item`
1. Le background-color de tout élément de rendu `table-column-group`
1. Le background-image de tout élément de rendu `table-column-group`
1. Le background-color de tout élément de rendu `table-column`
1. Le background-image de tout élément de rendu `table-column`
1. Le background-color de tout élément de rendu `table-row-group` (`table-header-group` et `table-footer-group` inclus ?)
1. Le background-image de tout élément de rendu `table-row-group` (`table-header-group` et `table-footer-group` inclus ?)
1. Le background-color de tout élément de rendu `table-row`
1. Le background-image de tout élément de rendu `table-row`
1. Le background-color de tout élément de rendu `table-cell`
1. Le background-image de tout élément de rendu `table-cell`
1. La bordure de tout élément de rendu `block`, `table` ou `list-item`

### III. Elements positionnés (display différent de `static`) possédant des z-index négatifs, 
dans l'ordre de la valeur du `z-index`, puis dans l'ordre naturel du DOM.

### IV. Elements blocs enfants d'un autre bloc que `<html>` et non positionnés
même ordre que pour "Elements bloc"

### V. Elements flottants enfants d'un autre bloc que `<html>` et non positionnés
dans l'ordre de la valeur du `z-index`, puis dans l'ordre naturel du DOM.

### VI. Elements en ligne générant un contexte d'empilement
1. Pour chaque élément qu'il contient, des enfants à la racine
2. Le `background-color` de cet élément
2. Le `background-image` de cet élément
2. Les bordures de cet élement
1. Puis le `background-color`, le background-image et les bordures de l'élément parent


