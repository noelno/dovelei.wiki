#Types de valeurs
1. **Valeur spécifiée** dans la feuille de style, héritée ou initiale inclus.  
1. **Valeur calculée** : adresses relatives converties en absolues, couleurs converties en rgb(x,x,x), mots-clés inherit et initial remplacés par les vraies valeurs...
1. **Valeur utilisée** : pourcentages et autres unités de mesure (em, rem...) convertis en pixels
1. **Valeur actuelle** : valeur utilisée pour le rendu physique (valeurs en pixels arrondies, couleurs en nuances de gris sur les écrans monochromes) 

#Valeurs globales
* `inherit`: style des règles ciblant l'élément parent
* `initial` : valeurs par défaut
* `unset` : annule les styles des règles ciblant l'élément

#width : auto
La valeur auto équivaut à : 
* toute la largeur disponible pour les éléments de type bloc
* tout l'espace disponible entre les points left et right pour les éléments positionnés en absolu et en fixe.  
Si left et right ne sont pas définis (par défaut valent auto), le bloc prend une largeur juste suffisante pour y faire entrer le contenu (_shrink-to-fit_)

#Sources
* http://iamvdo.me/blog/la-cascade-css-avancee-all-initial-et-unset
* https://blog.goetter.fr/2011/11/30/width-100-tu-es-le-mal/