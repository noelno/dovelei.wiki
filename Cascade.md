#Règles de priorisation des règles CSS 

Le **parseur** du navigateur est un outil d'analyse qui permet notamment au navigateur de parcourir et de vérifier chacun des sélecteurs CSS, et de leur attribuer le traitement suivant : 

1. Récupérer les règles concernant le sélecteur, en fonction du type de sélecteur : 
    * les r
1. Tri des règles par **origine** et par **importance** (poids)
    * Origine : !important, en-ligne, interne (en-tête), liée, importée, utilisateur, navigateur
    * Importance : !important, auteur, utilisateur, navigateur
1. Tri des règles par **spécificité du sélecteur** CSS. Les sélecteurs spécifiques vont prendre le dessus sur les sélecteurs plus généraux.
1. Tri par **ordre**. Ayant la même origine, la même importance et la même spécificité, la règle déclarée en dernier (la plus proche de l'élément sélectionné) gagne.
