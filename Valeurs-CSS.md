#Types de valeurs
1. **Valeur spécifiée** dans la feuille de style, héritée ou initiale inclus.  
1. **Valeur calculée** : adresses relatives converties en absolues, couleurs converties en rgb(x,x,x), mots-clés inherit et initial remplacés par les vraies valeurs...
1. **Valeur utilisée** : pourcentages et autres unités de mesure (em, rem...) convertis en pixels
1. **Valeur actuelle** : valeur utilisée pour le rendu physique (valeurs en pixels arrondies, couleurs en nuances de gris sur les écrans monochromes) 

#Valeurs globales
* `inherit`: style des règles ciblant l'élément parent
* `initial` : valeurs par défaut
* `unset` : annule les styles des règles ciblant l'élément

#Sources
* http://iamvdo.me/blog/la-cascade-css-avancee-all-initial-et-unset