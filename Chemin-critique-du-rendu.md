How browsers work ?

1. Conversion des bytes en caractères en fonction de l’encodage du fichier
2. Tokenisation des caractères. En se basant sur la grammaire du langage HTML, définit des jetons : balise ouvrante, balise fermante, donnée seule
3. Construction en simultané des arbres DOM et CSSOM, chacun constitués de noeuds


Firefox a 2 arbres supplémentaires pour traiter les styles : un arbre pour les règles CSS et un arbre de contexte de style
Webkit n’a pas ces arbres, chaque noeud du DOM pointe directement vers le bon style.
Le contexte de style contient en cache toutes les valeurs finales (valeurs en px au lieu des % par exemple), ce qui évite aux autres noeuds partageant les mêmes styles de devoir refaire le calcul.
Toutes les règles qui matchent sont stockées dans un arbre. Les noeuds au plus profond de l’arbre (généralement les plus spécifiques) ont la priorité. L’arbre contient tous les chemins des règles qui ont été identifiées. Lazy load :  dès qu’un noeud de style doit être processé, la route du style est ajoutée à l’arbre

Les style contexts contiennent des structs contenant des infos de style d’une certaine catégorie (bordure, couleur…)
Les propriétés du struct sont soit définies pour l’élément, soit héritées d’un parent. C’est pourquoi les noeuds les plus profonds sont traités en priorité : s’il n’ont pas de propriété définie dans le struct, on remonte regarder dans le struct du noeud parent.

Je descends dans l’arbre, parse le HTML pour créer un élément div.
Pour créer le style contexte de cet élément :
- on liste toutes les règles matchant cet élément
- on parcourt l’arbre des règles en suivant un parcours corr
on commence par suivre une route dans l’arbre des règles de style. L’arbre des règles peut ne pas avoir préchargé tous les noeuds. On commence du noeud le plus spécifique et on remonte au parent pour remplir le struct.
