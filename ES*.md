# ES3

## Contextes d'exécution

Un contexte global (root) par script / balise script / attribut JS  
Un nouveau contexte qui s'empile par dessus à chaque appel de fonction.  
Le contexte se dépile à chaque return ou fin de fonction.  
Si une fonction s'appelle récursivement, l'empilement se poursuit autant de fois que la fonction s'appelle  