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
Les traitements (instructions) opèrent sur des données (ex : modifier des valeurs)
Les données influencent les traitements (en fonction des valeurs, conditions d'exécution)
Une variable = zone mémoire ayant son nom (identificateur) où l’on peut stocker une valeur et à laquelle on doit spécifier un type.
Déclarer une variable avec la syntaxe suivante : type nom = valeur ;  ou type nom  ;
(on n’est pas obligé d’attribuer immédiatement une valeur à la variable déclarée)
Initialiser variable c’est faire la déclaration + l’attribution de valeur.
On n'est pas obligé d'initialiser une variable tant que l'on ne s'en sert pas.
Les types courants :
int = un nombre entier ; double = un nombre décimal; char = un caractère
Le type de la variable ne change plus après déclaration.
On peut déclarer plusieurs variables du même type sur une même ligne, même avec des valeurs différentes (ex int p=1, q = 0, y;\\y n'a pas de valeur mais est quand même déclaré) mais ce type de rédaction est déconseillé.
Conventions pour nommer ses variables : les caractères autorisés sont les alphadécimaux et _$ sauf pour le premier caractère qui doit forcément être alphadécimal . Java est sensible à la casse (variable et Variable sont deux noms de variables différents). Ce ne doit pas être un mot clé Java existant. Les mêmes conventions que PHP s’appliquent : 1er mot en minuscule, mots suivants avec 1ere lettre majuscule
Déclarer une constante = le mot cle "final" précède la déclaration. Les CONSTANTES s'écrivent en majuscule avec des tirets bas (_) pour séparer les mots. (ex : final int VITESSE_DE_LA_LUMIERE = 27 ;)
Affectation : elle s’effectue avec l’opérateur = (donc le signe = n’est pas un signe d’égalité en Java !) 
Syntaxe : nomVariable = valeur ;
La valeur de droite est copiée et est enregistrée dans la case mémoire de la variable à gauche. Pour que cela fonctionne correctement la valeur doit correspondre au type de la variable (exception cependant avec les types de nombres, voir la suite). 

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
    } }
Dans ce programme a prend la valeur de b, donc a = 2.
Ensuite b, qui est toujours égal à 2 prend la valeur de a. a étant désormais égal à 2, b est toujours égal à 2.
On peut écrire c = c +1 par le programme calcule d’abord l’expression c + 1 et affecte le résultat à c, ce qui donne ici 2 + 1 = 3, affecté à la variable c qui vaut désormais 3.


Expressions

Expression : valeur littérale (un nombre. Ex : 2) ou une formule mettant en œuvre des opérateurs (un calcul ex = 2 * 2 ; a * a ;…)

Valeurs des expressions : 1 est de type int, 1.0 est de type double
Notation scientifique : syntaxe = 2e3 = 2x10^3 (aeb = ax10^b)
 1.3e-3 = 1.3x10^-3
En notation scientifique le type est celui du chiffre précédant le e (ici 1.3 donc double).
/ !\ A savoir pour la division : s’il s’agit d’une division deux entiers (de type int), la division sera une division euclidienne
ex : Si j'affecte 1/2 à x, initialisé double, (double x ; x = 1 /2 ;), le résultat sera 0.0 car 1/2 = 0 reste 1 en division euclidienne.

Opérateurs :
- les classiques + - * /
- les opérateurs d’assignations combinés +=, -=, *=, /=, %=
- l’opérateur modulo (%) pour le type int uniquement
ex : 11%4=3 (car 11=2x4+3)
- les opérateurs d'incrémentation et de décrémentation ++ et --
++23==24 
++variable==variable+1
Si je veux affecter la valeur d'un double à un int, le programme affiche un message d'erreur signalant une éventuelle perte de précision.
En revanche si j’affecte la valeur d'un int à un double il n’y a aucun problème le programme fait la conversion tout seul.

Fonctions mathématiques :
Syntaxe :  Math.nomFonction(expression1, expression2,...)
Entre parenthèses les valeurs nécessaires au calcul s’il y en a (sinon cf. Math.nomConstante)
Ex : Math.min(a, b) retourne la plus petite des valeurs envoyées (les valeurs de a et de b). Les deux valeurs doivent être de même type. 
La liste des noms de fonctions mathématiques est ici : http://docs.oracle.com/javase/7/docs/api/java/lang/Math.html 
Autre syntaxe pour une constante mathématique : Math.nomConstante
ex Math.PI est pi (type double)
Variables : lecture et écriture

Pour écrire à l’écran :
	  System.out.print("Bonjour vous avez "+age+"ans.") ;
System.out désigne la sortie (out) terminal qui est l’écran. Ici on demande au programme d’envoyer la chaîne de caractère à la sortie terminal et l’y afficher (print).
Il existe aussi la méthode println :  System.out.println() ; qui fait la même chose mais effectue ensuite un retour à la ligne.

+ est l’opérateur de concaténation en Java: quand on veut afficher une variable ou la valeur d’une expression dans une chaîne de caractère on doit la laisser hors des guillemets mais il faut la rattacher à la chaine en utilisant des opérateurs + au niveau des guillemets. 
La variable ou l’expression est évaluée avant l’affichage.
ex : System.out.println("Le carre de "+n+" est "+n*n) ;
Attention : si l’expression est une somme, la placer entre parenthèse pour éviter que le programme n’interprète le + comme un caractère de concaténation.
ex : System.out.println("3 + 3 = "+(3+3)) ;

Quand on veut afficher une variable seule, pas besoin de guillemets :
System.out.println(nomVariable) ;
Pour intervertir les valeurs de deux variables a et b, deux possibilités :
- utiliser une variable temporaire qui va stocker la valeur de a, a prendra la valeur de b et b va récupérer l’ancienne valeur de a dans la variable temporaire.
- utiliser la méthode de l’interversion sans mémoire avec ces trois instructions :
b = a – b ;  a = a – b ; b = a + b ; 

Test :

public class interversion
	{
	    public static void main(String[] args)
	    {
	        int a = 3;
	        int b = 5;
	        System.out.println("a = "+a+", b = "+b) ;
	        
	        b = a - b ;
	        a = a - b ;
	        b = a + b ; 
	        System.out.println("a = "+a+", b = "+b) ;
	    }
	}


Dans l’exemple qui précède le résultat affiché sera :
a = 3, b = 5
a = 5, b = 3

Pour lire une valeur au clavier :
- Importer la classe Scanner : import java.util.Scanner ; (la majuscule à Scanner est importante, on rappelle que Java est sensible à la casse)
- Créer un objet Scanner, c'est-à-dire affecter à une variable nomVariable de classe « Scanner » la valeur new.Scanner() ayant pour paramètre l’entrée système, c'est-à-dire le clavier (System.in). C’est cet objet qui va lire l’entrée clavier.
- Pour récupérer une valeur il faut utiliser la méthode nomVariable.nextInt(), qui va retourner la prochaine valeur entière saisie au clavier après avoir appuyé sur entrée. Cette valeur doit être stockée dans une variable pour pouvoir être réutilisée ensuite.

Codé cela donne par exemple :
import java.util.Scanner;
public class coursera
	{
	    public static void main(String[] args)
	    {
	    	Scanner nomVariable = new Scanner(System.in);
	    	System.out.print("Saissisez une valeur : ");
	    	int n = nomVariable.nextInt();
	       System.out.println("Le carre de "+n+" est "+n*n) ;

	    }
	}

On peut donc initialiser la variable stockant la valeur saisie qu’au moment de la saisie (ici on initialise n entier et la valeur est l’entier saisi).
Evidemment il y a autant de méthodes que de types : nextInt, nextFloat, nextChar…  Le type String (chaîne de caractère) a la méthode nextLine (et non pas nextString comme on pourrait le déduire) pour récupérer une chaîne de caractère jusqu’à la fin de la ligne. 

Exemple : je code ceci
import java.util.Scanner;
public class coursera
	{
	    public static void main(String[] args)
	    {
	    	Scanner nomVariable = new Scanner(System.in);
	    	System.out.print("Saissisez une valeur : ");
	    	int a = nomVariable.nextInt();
	    	String b = nomVariable.nextLine();
	        System.out.println("Vous avez saisi "+a+b) ;

	    }
	}

Si l’utilisateur écrit en une seule fois "23 francs" et appuie sur entrée, le 23 sera stocké dans a et le " francs" (espace compris) sera stocké dans b.
/ !\ Le retour chariot est compté comme chaîne de caractère :
Si l’utilisateur écrit en deux fois "23 francs" (il saisit "23", appuie sur entrée et s’apprête à saisir "francs"), 23 sera stocké dans a mais le retour chariot sera stocké dans b, et donc l’utilisateur ne pourra pas écrire "francs".

Les parades possibles :
- ajouter un nextLine spécifiquement pour le retour chariot
- utiliser une structure conditionnelle qui va vérifier si la chaine est vide ou pas, et dans le cas où elle l’est, faire un nextLine avec la même variable qui va stocker la chaine de caractère suivante.



Corrigé des exercices de la semaine 1

Exercice 1 : Écrivez un programme Age.java qui :
1. demande son âge à l'utilisateur ;
2. lit la réponse de l'utilisateur et l'enregistre dans une variable age de type entier ;
3. calcule l'année de naissance (à un an près) de l'utilisateur et l'enregistre dans la variable annee de type entier ;
4. affiche l'année de naissance ainsi calculée.

Exemple d'exécution du programme: 


Donnez votre age : 20
Votre année de naissance est : 1994

import java.util.Scanner;

class Age {

    public static void main(String[] args) {
        final int ANNEE_COURANTE = 2014; // on fera mieux plus tard !

        Scanner input = new Scanner(System.in);

        System.out.println("Donnez votre age : ");

        int age = input.nextInt();

        int annee = ANNEE_COURANTE - age;

        // à partir de la semaine prochaine on pourra
        // tester si l'utilisateur ne nous dit pas de bêtise sur son age !

        System.out.println("Votre annee de naissance est : " + annee);
    }
}


Exercice 2. La fondue : le but de cet exercice est d'écrire un programme qui permet d'adapter automatiquement, en fonction du nombre de convives, les quantités d'ingrédients nécessaires à la confection d'une fondue fribourgeoise (au pur Vacherin fribourgeois ; une recette typiquement suisse, mais à ne pas confondre avec la fondue «moitié-moitié», suisse également ;-) ).
Ecrivez un programme Fondue.java qui :
1. déclare une constante BASE, initialisée à 4, et qui indique le nombre de personnes pour laquelle est conçue la recette de base ;
2. déclare une variable fromage, initialisée à 800.0, qui donne la quantité de fromage en grammes nécessaire pour BASE personnes (du «Vacherin fribourgeois» en l'occurrence !) ;
3. déclare une variable eau, initialisée à 2.0, qui donne la quantité d'eau en décilitres nécessaire pour BASE personnes ;
4. déclare une variable ail, initialisée à 2.0, qui donne le nombre de gousses d'ail nécessaires pour BASE personnes (on choisit le type double car on veut pouvoir utiliser des moitiés de gousses par exemple) ;
5. déclare une variable pain, initialisée à 400.0, qui donne la quantité de pain en grammes nécessaire pour BASE personnes ;
6. demande à l'utilisateur d'introduire le nombre de convives pour lequel on veut préparer la recette ;
7. lit la réponse de l'utilisateur et l'enregistre dans une variable nbConvives de type entier ;
8. adapte les quantités de chaque ingrédient en faisant une règle de trois (nouvelleQuantite = quantiteDeBase * nbConvives / BASE ) ;
9. et affiche la recette pour le nombre de convives voulus selon l'exemple ci-dessous.
Exemple d'exécution du programme
Entrez le nombre de personne(s) conviées à la fondue : 3

Pour faire une fondue fribourgeoise pour 3 personnes, il vous faut : 
 - 600.0 gr de Vacherin fribourgeois
 - 1.5 dl d'eau
 - 1.5 gousse(s) d'ail
 - 300.0 gr de pain
 - du poivre à volonté

import java.util.Scanner;
public class Fondue {
    
    private static Scanner clavier = new Scanner(System.in);

    public static void main(String[] args) {
        final int BASE = 4;     // nombre de personnes pour la recette de base
        
        // Pour faire une fondue fribourgeoise pour 4 personnes il faut : 
        
        double fromage = 800;   // 800gr de Vacherin fribourgeois
        double eau = 2;     // 2dl d'eau
        double ail = 2;     // 2 gousses d'ail
        double pain = 400;  // 400 gr de pain
        
        // On supposera pour cet exercice que l'utilisateur ne saisit que des valeurs strictement positives
        // mais nous pourrons faire mieux dès la semaine prochaine
        System.out.print("Entrez le nombre de personnes conviées à la fondue : ");
        int nbConvives = clavier.nextInt();
        
        // Mise à jour des quantités en fonction du nombre de convives :
        double ratio = nbConvives;
        ratio /= BASE;
        fromage *= ratio;
        eau     *= ratio;
        ail     *= ratio;
        pain    *= ratio;

        System.out.println();
        System.out.print("Pour faire une fondue fribourgeoise pour " + nbConvives + " personne(s), ");
        System.out.println("il vous faut : ");
        System.out.println(" - " + fromage + " gr de Vacherin fribourgeois");
        System.out.println(" - " + eau + " dl d'eau");
        System.out.println(" - " + ail + " gousse(s) d'ail");
        System.out.println(" - " + pain + " gr de pain");
        System.out.println(" - du poivre à volonté");
    }
    
}
 

Exercice 3. Polynôme. Écrivez un petit programme Java, Degre3.java, vous permettant d'évaluer un polynôme du 3ème degré de la forme:

((a+b)/2)x3 + (a+b)2x2 + a + b + c 

Exemple d'exécution: 

  Entrez a (int) : 1
  Entrez b (int) : 2
  Entrez c (int) : 3
  Entrez x (double) : 3.5
  La valeur du polynôme est : 180.5625 
Notez qu'il n'y a pas d'opérateur simple pour la puissance 3 en Java. Il faut utiliser des multiplications. Vous introduirez également au besoin des variables auxiliaires pour rendre le calcul plus efficace. N'oubliez pas de faire en sorte que le nom de la classe soit identique au nom du fichier.
import java.util.Scanner;
class Degre3 {
    private static Scanner scanner = new Scanner(System.in);
    public static void main(String[] args) {
        System.out.print("Entrez le coefficient a (int): ");
        int a = scanner.nextInt();
        System.out.print("Entrez le coefficient b (int) ");
        int b = scanner.nextInt();
        System.out.print("Entrez le coefficient c (int) ");
        int c = scanner.nextInt();
        
        System.out.print("Entrez la valeur de la variable x (double) ");
        double x = scanner.nextDouble();

        // variables intermédiaires pour remplacer a+b et x*x revenant souvent dans la formule
        double xx = x*x ; 
        double aub = a + b ; 
        double result = aub/2*xx*x + aub*aub*xx + a + b + c;
        System.out.print("La valeur du polynôme est : " + result);
    }
}
A noter : en saisissant "3.5" il se peut qu’une erreur se produise. Saisir "3,5" à la place.
A noter aussi : aub donne un résultat entier mais il est ici converti en double car on le divisera par 2 pour trouver result, et sans cette conversion le calcul est faussé.
Exercice 4. Permutation : Implémentez en Java un algorithme vous permettant de permuter les valeurs de deux variables. 

Exemple d'exécution: 

  Entrez x: 1
  Entrez y: 2
  Avant permutation:
  x : 1
  y : 2
  Après permutation:
  x : 2
  y : 1

import java.util.Scanner;

class Permutation {

    private static Scanner scanner = new Scanner(System.in);

    public static void main(String[] args) {
        System.out.print("Entrez x: ");
        int x = scanner.nextInt();

        System.out.print("Entrez y: ");
        int y = scanner.nextInt();

        System.out.println("Avant permutation: ");
        System.out.println("x : " + x);
        System.out.println("y : " + y);

        int tmp = x;
        x = y;
        y = tmp;

        System.out.println("Après permutation: ");
        System.out.println("x : " + x);
        System.out.println("y : " + y);
    }
}

Exercice 5. Roses Blanches : Une tante fortunée vous envoie un jour une petite enveloppe, en francs tout ronds, pour vous aider à financer vos études. L'étudiant prévoyant et organisé que vous êtes décide de gérer cette somme de la façon suivante:
Les trois quarts de cette somme seront dédiés à l'achat de livres et fournitures
Le reste sera équitablement réparti entre les rubriques :
cafés,
abonnement au «Flash Informatique»,
billets de métro
Vous décidez également de gérer cette somme en francs tout rond. Le reste de l'argent sera destiné à acheter un bouquet de fleur à votre maman pour la prochaine fête des mères. En supposant qu'un café vaut 2 Frs, qu'un numéro du «Flash Informatique » en vaut 4 et qu'un billet de métro vaut 3 Frs, écrivez le programme RoseBlanches.java vous permettant de produire la sortie suivante: 

Exemple d'exécution du programme: 


  Combien avez-vous reçu d'argent (Frs)? 800
  Livre et Fournitures: 600 Frs
  Vous pouvez ensuite acheter:
   33 cafés
   16 numéros du Flash Informatique
   22 billets de métro
  et il vous restera 4 Frs pour les roses blanches.

import java.util.Scanner;

class RosesBlanches {

    private static Scanner scanner = new Scanner(System.in);

    public static void main(String args[]) {
        // Entrée de données
        System.out.print("Combien avez-vous reçu d'argent (Frs):) ");
        int budget = scanner.nextInt();

        // Calcul du budget livres & fournitures
        int budgetLivres = budget * 3 / 4;
        int resteBudget = budget - budgetLivres;

        // Calcul du budget pour les trois autres rubriques
        int autre = resteBudget / 3;

        // Calcul du nombre de cafés
        int nbcafes = autre / 2;

        // Calcul du nombre de numéros du Flash
        int nbFlash = autre / 4;

        // Calcul du nombre de billets de TSOL
        int nbBillets = autre / 3;

        // Calcul de l'argent restant
        int reste = autre % 2 + autre % 4 + autre % 3 + resteBudget % 3;

        // Affichage des résultats
        System.out.println("Livres et Fournitures: " + budgetLivres + " Frs.");
        System.out.println("Vous pouvez ensuite acheter:");
        System.out.println(" " + nbcafes + " cafes");
        System.out.println(" " + nbFlash + " numéros du Flash");
        System.out.println(" " + nbBillets + " billets de métro");
        System.out.println("et il vous restera " + reste + " Frs pour les roses blanches.");
    }
}

