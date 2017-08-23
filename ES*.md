# Contextes d'exécution

Cf. "Pile d'exécution" dans l'onglet "Débogueur" (Console Firefox), ou "Call Stack" dans l'onglet "Sources" (Console Chrome).  

Les exemples qui suivent sont faits pour être testés dans votre console.

Un **contexte global** (root) par script / balise script / attribut JS sur une balise HTML.  
(Chaque script, balise script ou attribut JS représente un **programme** - et pas l'ensemble des scripts de la page comme on pourrait le croire).  

Un nouveau contexte s'empile par-dessus le contexte global à chaque appel de fonction : 

```html
<script>
function a(){
    b();
}
function b(){
    debugger;
}
a();
</script>
```

Dans cet exemple, on a une pile de trois contextes : le global, le contexte de `a()` et le contexte de `b()`.  
Le contexte au sommet de la pile est le **contexte actif**. Au moment où s'exécute `debugger`, le contexte de `b()` est le contexte actif.  
Le contexte se dépile à chaque `return` ou fin de fonction.  

Si une fonction s'appelle récursivement, l'empilement se poursuit autant de fois que la fonction s'appelle : 

```html
<script>
function a(i){
    if(i < 3){
        a(i + 1);
    }
    else{
         debugger;
    }
}
a(0);
</script>
```

Dans cet exemple on a une pile de cinq contextes : quatre fois celui de a(), et une fois le global.

## Déclinaisons de code exécutable
* **code (de contexte) global** : tout code s'exécutant hors d'une fonction
* **code (de contexte) de fonction** : tout code s'exécutant dans une fonction, ou étant inclus via `require` ou `include`
* **contexte appelant** : contexte qui appelle la fonction `eval()`. En ES3 et 4 le code déclaré dans `eval()` affecte le contexte appelant. En ES5 et +, `eval()` s'exécute dans un bac à sable.


# Objet des variables

Cf. "Variables" dans l'onglet "Débogueur".  
Chaque contexte d'exécution a son propre objet des variables (**VO**) lui permettant de stocker sous forme de propriétés :  

* les déclarations de variables (**VD**)
* les déclarations de fonction (**FD**)
* les paramètres formels (**FP**) de fonction s'il s'agit d'un contexte de fonction

("formels" = définis dans la signature de la fonction, "réels" = ont été initialisés. Il est autorisé d'appeler une fonction en lui communiquant moins de paramètres que ce qui est formellement attendu, les autres paramètres non initialisés auront pour valeur `undefined`)

L'Objet Global (**GO**) est l'objet des variables commun à tous les contextes globaux de la page. Ce qui explique qu'en dépit du fait qu'il y ait un contexte global par programme, chaque programme ait accès aux variables et fonctions déclarées dans les programmes précédents.  
L'OG est crée à l'initialisation du premier programme et est détruit au dernier programme.   
Cet OG est initialisé avec des propriétés de base : `Math`, `String`, `Date`, `parseInt`… ainsi qu'une propriété étant une référence à lui-même = `window` dans un navigateur, ou `global` dans Node.js   
À tester : `console.log(window)`, puis cliquer sur l'objet window en vert pour voir le contenu du GO.  

L'Objet d'Activation (**A0**) est l'objet des variables spécifiques à une fonction. Il est crée lorsque l'on entre dans une fonction (contexte actif). Il contient au moins une propriété, l'Objet des arguments (**ArgO**).  
L'ArgO contient trois propriétés : `callee` (équivalent du this), `length` (le nombre d'arguments réellement passés) et [properties-index] (les valeurs des arguments réellement passés).  
L'AO d'une fonction a en commun avec son Objet Arguments les paramètres de fonction qui ont bien été initialisés à l'appel de fonction, et uniquement ceux-là.  
À tester : `console.log(mafonction().arguments); debugger;` pour visualiser le contenu de l'`ArgO` de cette fonction.  
À partir de ES5, le concept de l'AO est remplacé par les _environnements lexicaux_.  

Exemple :
```html
<script>
    var numbers = function(i,j){
	var numbers = [1,2];
	var toString = function (){
		return "Your numbers are " + i + " and " + j + ".";
	}
	function show(){
		console.log(toString());
	}
	(function(){});
    }
numbers(3);
</script>
```

Ce qui se passe au moment de l'exécution de l'instruction `numbers(3)` :
1. Entrée dans le contexte de fonction lié à numbers : AO(<number>) en pseudo-code
2. Création d'une propriété pour chaque paramètre formel déclaré en signature de la fonction, dans AO(<number>)
   AO(<numbers>) = {
    i: 3,
    j: undefined
   }
3. Création (ou surcharge si existant) d'une propriété pour chaque fonction déclarée dans AO(<number>).
    Les FE (Expressions de Fonctions) et les IIFE ne sont pas concernés
   AO(<numbers>) = {
    i: 3,
    j: undefined,
	show: référence à la fonction déclarée dans numbers()
	toString: toString() //une des nombreuses fonctions par défaut. Les autres sont masquées ici par souci de simplification
	…
   }
4. Création d'une propriété pour chaque variable déclarée dans AO(<number>), initialisée à undefined.
    Dans le cas où une fonction ou un paramètre de fonction porte déjà le même nom, cette variable n'est pas créée.
	
   AO(<numbers>) = {
    i: 3,
    j: undefined,
	numbers: undefined,
	show: référence à la fonction déclarée dans numbers(),
	toString: toString()//pas d'effet sur toString
	…
	
   }
5. Exécution du code de la fonction
