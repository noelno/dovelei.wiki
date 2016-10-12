wip

Contexte d'empilement
le bas de la pile est le plus éloigné de l'utilisateur, juste avant le fond : le canvas, le haut de la pile est la plus en avant. Plus la valeur de l'indice z est élevée, plus l'élément est en haut de la pile.

De bas en haut de la pile:

1. Element racine (<html>)
- Le background-color de <html>
- Le background-image de <html>

2. Elements bloc (excepté <html>)
- Le background-color de tout élément de rendu bloc, table ou list-item
- Le background-image de tout élément de rendu bloc, table ou list-item
- Le background-color de tout élément de rendu table-column-group
- Le background-image de tout élément de rendu table-column-group
- Le background-color de tout élément de rendu table-column
- Le background-image de tout élément de rendu table-column
- Le background-color de tout élément de rendu table-row-group (table-header-group et table-footer-group inclus ?)
- Le background-image de tout élément de rendu table-row-group (table-header-group et table-footer-group inclus ?)
- Le background-color de tout élément de rendu table-row
- Le background-image de tout élément de rendu table-row
- Le background-color de tout élément de rendu table-cell
- Le background-image de tout élément de rendu table-cell
- La bordure de tout élément de rendu bloc, list-item ou table

3. Elements positionnés (display différent de static) possédant des z-index négatifs, dans l'ordre de la valeur du z-index, puis dans l'ordre naturel du DOM.

4. Elements blocs enfants d'un autre bloc que <html> et non positionnés
Même ordre que pour 2. Elements bloc

5. 

