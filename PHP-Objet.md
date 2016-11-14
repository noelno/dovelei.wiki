Intérêt de l'objet au lieu du procédural : plus clair, mieux organisé.  
Par convention, un fichier par classe.  

## Appel
`$instance = new Classe();` //nouvelle instance de classe  
`$instance->propriete;` //accès à une propriété (sans le `$`)  
`$instance->methode();` //appel à une méthode  
mot-clé `$this` pour faire référence à la valeur de la propriété de l'instance (`$this->propriete`)  

	class Personnage{
		
		private $nom;
		private $vie = 80;
		private $atk = 20;

		
		public function __construct($nom){
			$this->nom = $nom;
		}
		public function regenerer($pt = null){
			if (is_null($pt)){
				$this->vie = 100;
			}
			else{
				$this->vie += $pt;
			}
		}
		public function mort(){
			return $this->vie <= 0;
		}
		public function attaque($perso){
			$perso->vie -= $this->atk;
		}
		public function getAtk(){
			return $this->atk;
		}
		public function setNom($nom){
			$this->nom = $nom;
		}
	}

En PHP on peut générer des propriétés à la volée, sans qu'elles ne figurent dans la déclaration de la classe (mais déconseillé)  
Passage des objets par référence  
Possibilité de paramètre par défaut ( `function nomFonction($variable = null)` )  

## Visibilité des propriétés et méthodes
**Public** : accessible de dedans et de dehors  
**Private** : accessible uniquement de l'intérieur (ou de l'extérieur avec une nouvelle fonction `get*()` qui retourne `$this->*`  
**Protected** : accessible de l'intérieur et par les classes héritières  

Pour qu'une variable soit interprétée dans une chaîne de caractère, les mettre entre `{}`

## Documentation PHPDOC
### Entête PHP
	/**
	 * Class nom
	 * Description
	 */
 
`@var type Description` //pour les propriétés  
`@param type Description` //pour les paramètres de méthodes  
`@return type Description` //pour la valeur retournée  

PHP Storm génère tous les commentaires PHPDoc automatiquement, et affiche les commentaires en infobulle.
Documenter progressivement.

## Méthodes statiques
Si pas besoin d'instance. Mot-clé `static` sur la propriété ou la méthode  
`Classe::methode()`  
`self::$propriete;` //fait appel à une propriété statique dans la définition de la classe (dollar obligatoire pour ne pas les confondre avec les constantes) ; self fait référence au nom de la classe
`self::methode();` //fait appel à une méthode statique dans la définition de la classe  
`private static const NOM_CONSTANTE;` //déclaration de propriété constante statique 
`self::propriete;` //fait appel à une propriété constante statique dans l'instance de classe  

## Héritage
Mot-clé `extends`

	class Archer enxtends Personnage{}

L'héritage offre les possibilités suivantes :
* Propriétés supplémentaires par-rapport à la classe parente
* Redéfinition des propriétés parentes (si `public` ou `protected`, en `private` les deux propriétés cohabitent)
* Redéfinition des méthodes (en conservant la même signature)
* `parent::nomMethode()` //Appeler la méthode parente dans la classe héritière 