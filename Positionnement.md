En cours de rédaction.

Flux normal : les éléments s'affichent les uns au dessus des autres, ou à côté dans le cas des éléments en ligne.

Relatif : un élément relatif se positionne
* par-rapport à son emplacement normal dans le flux, si aucun des ancêtres n'est en position absolue
* par-rapport à l'emplacement du premier ancêtre en position absolue
Les chevauchements sont possibles.

Flottant : un élément flottant est déplacé dans le flux, il se cale à gauche ou à droite de son conteneur.
Le contenu qui suit cet élément dans le DOM s'écoule à côté de lui s'il y a la place.

Techniques de positionnement : (à venir : exemples en liens)
* Center un bloc horizontalement grâce à margin: 0 auto;
* Utiliser le modèle tabulaire pour changer la position de blocs sans JavaScript (changement de rendu + media query)
* Utiliser le modèle tabulaire pour center n'importe quel élément verticalement ET horizontalement
* Créer un tableau de données entièrement responsive (en placant en display:none certaines colonnes)
* Créer un layout à plusieurs colonnes en combinant float ainsi que des largeurs et des marges déclarées en pourcentage [IE6]
* Faire en sorte que deux colonnes aient la même hauteur (non fixe) avec un élément vide (br, hr...) portant les propriétés clear: both et visibility: hidden [IE6]
