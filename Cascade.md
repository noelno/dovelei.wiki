#Règles de priorisation des règles CSS 

Le **parseur** est un outil d'analyse du navigateur, qui lui permet notamment de parcourir et de vérifier chacun des sélecteurs CSS, et de lui attribuer le traitement suivant : 

##I. Récupérer les règles concernant le sélecteur, en fonction du type de son dernier composant

Le composant étant le dernier sélecteur d'une règle CSS. Par exemple pour la règle `div ul .nouveau { ... }`, les sélecteurs sont `div ul .nouveau` et le composant est `.nouveau`.

    * pour les sélecteurs dont le dernier composant n'est **pas un id** (#), le parseur récupère toutes les règles en ignorant automatiquement toutes celles ciblant un id.
    * pour les sélecteurs dont le dernier composant n'est **pas une classe** (.), le parseur récupère toutes les règles en ignorant automatiquement celles ciblant une classe.
    * pour les sélecteurs dont le dernier composant n'est **pas un élément** (`<balise>`), le parseur récupère toutes les règles en ignorant automatiquement celles ciblant un élément.
    * par contre le parseur récupère toutes les règles universelles. 

Ce procédé permet d'optimiser le temps de _parsing_, en réduisant le nombre de règles à analyser.

##II. Analyser les règles et identifier celles qui ciblent l'élément

Le parseur analyse chaque règle en lisant les sélecteurs de droite à gauche, ce qui lui permet de savoir immédiatement 

##II. Tri des règles par **origine** et par **importance** (poids)
    * Origine : !important, en-ligne, interne (en-tête), liée, importée, utilisateur, navigateur
    * Importance : !important, auteur, utilisateur, navigateur
1. Tri des règles par **spécificité du sélecteur** CSS. Les sélecteurs spécifiques vont prendre le dessus sur les sélecteurs plus généraux.
1. Tri par **ordre**. Ayant la même origine, la même importance et la même spécificité, la règle déclarée en dernier (la plus proche de l'élément sélectionné) gagne.
