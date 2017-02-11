**Comment s’exécute un programme** : le microprocesseur lit uniquement les instructions machine. Quand on programme en Java par exemple, le programme est compilé en bytecode, puis traduit en instructions machine par une machine virtuelle.   

**Comment programme t-on ?**  

1. Réfléchir au problème donné
1. Concevoir la séquence d'instructions (algo)
1. Coder son algo
1. Compiler
1. Tester
1. Revoir la séquence d'instructions (2.) en cas de gros souci

Code de base :

    public class HelloWorld
    {
        public static void main(String[] args)
        {
            System.out.println(“Hello, world!”);
        }
    }

**Que faire en cas d'erreur à la compilation ?**  
Souvent plusieurs erreurs de compilation sont dues à une seule erreur se situant plus haut dans le code
- Corriger la première erreur et recompiler
- Vérifier la ligne indiquée par le compilateur et la ligne qui précède, comprendre le message d'erreur fourni par le compilateur pour corriger la ligne fautive


# Variables
Les _traitements_ (instructions) opèrent sur des _données_ (ex : modifier des valeurs)  
Les _données_ influencent les _traitements_ (en fonction des valeurs, conditions d'exécution)  

Une **variable** = zone mémoire ayant son nom (identificateur) où l’on peut stocker une valeur et à laquelle on doit spécifier un type.

**Déclarer** une variable avec la syntaxe suivante : `type nom = valeur;`  ou `type nom;` (on n’est pas obligé d’attribuer immédiatement une valeur à la variable déclarée)  
**Initialiser** une variable c’est faire la déclaration + l’attribution de valeur.  
On n'est pas obligé d'initialiser une variable tant que l'on ne s'en sert pas.  

**Les types courants :**  
int = un nombre entier ; double = un nombre décimal; char = un caractère

**Le type de la variable ne change plus après déclaration.**

On peut déclarer plusieurs variables du même type sur une même ligne, même avec des valeurs différentes (ex `int p=1, q = 0, y;\\y n'a pas de valeur mais est quand même déclaré`) mais ce type de rédaction est déconseillé.  

**Conventions pour nommer ses variables :** les caractères autorisés sont les alphadécimaux et _$ sauf pour le premier caractère qui doit forcément être alphadécimal . **Java est sensible à la casse** (variable et Variable sont deux noms de variables différents). Ce ne doit pas être un mot clé Java existant. Les mêmes conventions que PHP s’appliquent : 1er mot en minuscule, mots suivants avec 1ere lettre majuscule (lowerCamelCase).

**Déclarer une constante** = le mot clé `final` précède la déclaration. Les CONSTANTES s'écrivent en majuscule avec des tirets bas (_) pour séparer les mots. (ex : `final int VITESSE_DE_LA_LUMIERE = 27;`)

**Affectation** : elle s’effectue avec l’opérateur = (donc le signe = n’est pas un signe d’égalité en Java !)  
Syntaxe : `nomVariable = valeur ;`  
La valeur de droite est copiée et enregistrée dans la case mémoire de la variable à gauche. Pour que cela fonctionne correctement la valeur doit correspondre au type de la variable (exception cependant avec les types de nombres, voir la suite). 

Exemple :

    public class Affectation
    {
        public static void main(String[] args)
        {
            int a = 1;
            int b = 2;
            int c = 3;

            a = b ;
            b = a ;
            c = c + 1 ;

	    System.out.print("a = "+a+", b = "+b+" et c = "+c) ;
        } 
    }

Dans ce programme `a` prend la valeur de `b`, donc `a = 2`.  
Ensuite `b`, qui est toujours égal à 2 prend la valeur de `a`. `a` étant désormais égal à 2, `b` est toujours égal à 2.  
On peut écrire `c = c +1` car le programme calcule d’abord l’expression `c + 1` et affecte le résultat à `c`, ce qui donne ici `2 + 1 = 3`, affecté à la variable `c` qui vaut désormais 3.  