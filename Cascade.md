#Règles de priorisation des règles CSS 

Le **parseur** est un outil d'analyse du navigateur, qui lui permet notamment de parcourir et de vérifier chacun des éléments HTML, et de lui attribuer le traitement suivant : 

##I. Récupérer toutes les règles CSS en filtrant les types ne correspondant pas

Le composant étant le dernier sélecteur d'une règle CSS. Par exemple pour la règle `div ul .nouveau { ... }`, les sélecteurs sont `div ul .nouveau` et le composant est `.nouveau`.

Le parseur récupère automatiquement : 
  * toutes les règles ciblant le bon élément (div, a, p...)
  * toutes les règles universelles (*, [attribut=valeur]...). 

Par contre il ignore automatiquement : 
  * les règles ciblant un identifiant, si l'élément n'a pas d'attribut `id`
  * les règles ciblant une classe, si l'élément n'a pas d'attribut `class`
 
Ce procédé permet d'optimiser le temps de _parsing_, en réduisant le nombre de règles à analyser. 

##II. Analyser les règles et identifier celles qui ciblent l'élément

Le parseur analyse chaque règle en lisant les morceaux des sélecteurs de droite à gauche, ce qui lui permet de savoir rapidement si l'élément est ciblé.  
Par exemple pour un élément `<div><p class="last"></p></div>`, le sélecteur `article p .last` sera analysé de droite à gauche, en commençant par .last, jusqu'à ce qu'il analyse `article` et s'aperçoive que le sélecteur ne correspond pas à l'élément.


##II. Tri des règles par **origine** et par **importance** (poids)
  * Origine : !important, en-ligne, interne (en-tête), liée, importée, utilisateur, navigateur
  * Importance : !important, auteur, utilisateur, navigateur
1. Tri des règles par **spécificité du sélecteur** CSS. Les sélecteurs spécifiques vont prendre le dessus sur les sélecteurs plus généraux.
1. Tri par **ordre**. Ayant la même origine, la même importance et la même spécificité, la règle déclarée en dernier (la plus proche de l'élément sélectionné) gagne.

#Recommandations
Pour des questions de performance : 
* limiter le recours aux règles universelles
* limiter la taille des sélecteurs (nombre de morceaux)
* éviter de créer un arbre DOM trop profond ou avec beaucoup d'éléments

#Sources
* Intégration web, de Corinne Schillinger
* https://marcarea.com/tuto/css-comprendre-la-cascade/
* http://perfectionkills.com/profiling-css-for-fun-and-profit-optimization-notes/#summary