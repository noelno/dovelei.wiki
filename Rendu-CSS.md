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
- comme les éléments inline : les uns à la suite des autres, occupe la place prise par son contenu
- comme les éléments block : peut être dimensionné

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