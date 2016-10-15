(en cours)
Ces attributs peuvent être utilisés sur tout élément HTML.

###hidden
Booléen. Spéficie que l'élément n'a pas besoin de l'attention de l'utilisateur à ce stade (signale une étape passée ou à venir). Une sorte de `display: none` avec une sémantique.  

Quelques règles d'utilisation :
* `hidden` ne doit pas être placé sur des éléments **qui pourraient apparaître dans un autre mode de présentation**.  
Par exemple masquer le contenu des autres onglets d'une boîte de dialogue est incorrect puisque ce contenu pourrait très bien être affiché sur un seul onglet, ou sur une seule page avec différentes sections pour chaque onglet. Par contre masquer le formulaire de connexion une fois que l'utilisateur a saisi ses identifiants et que le tableau de bord est en cours de chargement est correct, puisque cela n'a pas de sens de montrer à la fois le tableau de bord et la demande de connexion. 
* Un élément ne portant pas l'attribut `hidden` ne doit pas faire de lien vers un élément `hidden`, que ce soit par l'attribut `for` de `label` et de `output`, `href` de `a`, sauf si cet élément en a besoin pour réaliser un traitement.
