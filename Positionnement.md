#Schémas de positionnement

##Flux normal
Les éléments s'affichent les uns au dessus des autres, ou à côté dans le cas des éléments en ligne.

##Relatif
Un élément relatif se positionne par-rapport à son emplacement normal dans le flux.

##Flottant
Un élément flottant est déplacé dans le flux, il se cale à gauche ou à droite de son conteneur.  
Le contenu qui suit cet élément dans le DOM s'écoule à côté de lui s'il y a la place.

##Absolu
Un élément absolu se positionne par-rapport à l'emplacement du premier ancêtre en position relative, ou à défaut par-rapport à la page.

##Fixed
Un élément fixed se positionne par-rapport à la fenêtre du navigateur.  
Disponible à partir de IE7. Pour les navigateurs plus anciens, recourir à la technique d'utiliser des sélécteurs ignorés par MSIE pour offrir un pitfall en absolute. 

#Techniques de positionnement
(à venir : exemples en liens)

##Centrer
* Center un bloc horizontalement grâce à margin: 0 auto;
* Utiliser le modèle tabulaire pour intervertir la position de blocs (changement de rendu + media query)
* Utiliser le modèle tabulaire pour center n'importe quel élément verticalement ET horizontalement
* Créer un tableau de données entièrement responsive (en placant en display:none sur certaines colonnes et changeant le rendu des cellules pour prendre moins de place)

##Layout
* Créer un menu restant visible même en scrollant grâce à l'attribut fixed
* Créer un layout à plusieurs colonnes en combinant float ainsi que des largeurs et des marges déclarées en pourcentage [IE6]
* Créer un layout à trois colonnes en combinant un positionnement absolu ainsi que des largeurs et des marges déclarées en pourcentage [IE6]
* Faire en sorte que deux colonnes aient la même hauteur (non fixe) avec un élément vide (br, hr...) portant les propriétés clear: both et visibility: hidden [IE6]

#Sources
* [Initiation au positionnement CSS (partie 2) | Alsacréations](http://www.alsacreations.com/tuto/lire/608-initiation-au-positionnement-css-partie-2.html)
* [ Apprendre les mises en page CSS](http://fr.learnlayout.com/)