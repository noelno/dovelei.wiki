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

### list-item (li)
- rendu de type block
- bénéficie des propriétés CSS list-*

### table
- 

### table-cell (td, th)
Comme inline-block : les uns à la suite des autres, occupe la place prise par son contenu, peut être dimensionné
Le bloc ne conserve pas sa largeur (width) si la fenêtre se réduit, il reste coûte que coûte dans le bloc parent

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

- les marges ne sont pas appliquées
- vertical-align aligne son contenu
- il doit impérativement être inclus dans un élément parent ayant pour rendu table-row, cet élément ayant lui-même pour parent un élément ayant pour rendu table pour éviter de créer des éléments fantômes qui pourraient perturber la mise en page 
- ce rendu va de pair avec table-layout, dont la valeur définit si l 
http://stackoverflow.com/a/15940240

    li              { display: list-item }
    head            { display: none }
    table           { display: table }
    tr              { display: table-row }
    thead           { display: table-header-group }
    tbody           { display: table-row-group }
    tfoot           { display: table-footer-group }
    col             { display: table-column }
    colgroup        { display: table-column-group }
    
    td, th          { display: table-cell }
    caption         { display: table-caption }
    input, select   { display: inline-block }

## Sources
http://stackoverflow.com/a/15940240
http://www.alsacreations.com/tuto/lire/1523-le-modele-tabulaire-en-css.html