Convention perso inspirée de nombreuses méthodes populaires.

# Fichiers
* En dessous de 500 lignes environ : un fichier CSS unique
* \+ de 500 lignes : fractionnement des fichiers CSS, ensuite importés et minifiés en un seul fichier avec Sass
    * les styles de base :
        * un **reset** customisé (ex : [normalize.css](https://necolas.github.io/normalize.css/) ou [reset.css](http://meyerweb.com/eric/tools/css/reset/)) + éventuel reset des éléments d'interaction
        * les styles **globaux** (modèle de boîte, texte - polices, icônes, titraille et principaux éléments éditoriaux - et éléments embarqués courants).   
Cf. la section base du framework [KNACSS](https://github.com/alsacreations/KNACSS/blob/master/css/knacss-unminified.css#L392) ou la base éditoriale de la [méthodologie Daisy](http://daisy.tetue.net/#edito)
        * _(optionnel)_ les classes **utilitaires** (ex : [KNACSS](http://knacss.com/KNACSS-cheatsheet.pdf) ou [clear.css](https://github.com/tetue/tinytypo/blob/master/css/clear.css))
    * la structure : 
        * _(optionnel)_ une **grille**
        * la disposition (**layout**) des principaux blocs, dont les éléments de **navigation**
    * les modules + les états + les surcharges Modernizer (ie, no-js...) : 
        * un fichier par **module**, ses sous-éléments, ses états et ses dégradations gracieuses
        * styles des **plugins** externes utilisés sur plusieurs pages
    * _(optionnel)_ les thèmes, un fichier par **thème**. Peut être inclus temporairement ou directement sur les quelques pages concernées.
    * _(optionnel)_ les styles d'**impression** print.css


# SMACSS, BEM et OOCSS

## OOCSS : objets CSS
* objet média - bloc contenant un média de **taille fixe** (image ou vidéo) et un texte d'accompagnement de taille variable. Ex : commentaire, présentation de l'auteur d'un article
* objet module - boîte générique pouvant contenir un header, un contenu principal et un footer

	.box {
	  display: block;
	  padding: 10px;
	}


	.message {
	  border-style: solid;
	  border-width: 1px 0;
	  font-weight: bold;
	}

	.message--error {
	  background-color: #fee;
	  color: #f00;
	}

	.message--success {
	  background-color: #efe;
	  color: #0f0;
	}

Séparer l'apparence de la structure :
* structure : dimensions et positionnement (modèle de boîte)
* apparence : couleur, style des SMACSS (noeuds texte)

	/**
	 * Text-level errors.
	 */
	.error-text {
	  color: red;
	  font-weight: bold;
	}

	/**
	 * Elements that contain errors.
	 */
	.error-box {
	  padding: 10px;
	  border: 1px solid;
	}

Séparer le conteneur de son contenant. Aucun style ne doit dépendre du parent de l'objet.


SMACSS

Base : html, body, a, a.hover + reset
Layout : grille et liste
Module : composant (.nav, .alert, .btn, .modal)
State :  is-active, is-inactive, is-expanded, is-hidden, pseudo-classes (:hover, :focus)
Thème : déclinaison par page ou section


BEM

Bloc : composant (champ, bouton, menu…) .bloc (lowerCamelCase)
Element : composant qui ne peut exister que dans un Bloc (entrée de menu) .bloc__element (.post-title, .post-date, .post-author, .post-thumb, .post-entry, .modal-header, .modal-body, .modal-footer)
Modificateur : caractéristique du composant : apparence, comportement, état. .bloc--modificateur ou .bloc__element--modificateur (--success, --submit)


# Convention d'écriture

Indentation : 2 espaces  
Table des matières, dans la feuille principale (main.scss) :

	/**
	 * SOMMAIRE
	 *
	 * SETTINGS
	 * Global...............Globally-available variables and config.
	 *
	 * TOOLS
	 * Mixins...............Useful mixins.
	 *
	 * GENERIC
	 * Normalize.css........A level playing field.
	 * Box-sizing...........Better default `box-sizing`.
	 *
	 * BASE
	 * Headings.............H1–H6 styles.
	 *
	 * OBJECTS
	 * Wrappers.............Wrapping and constraining elements.
	 *
	 * COMPONENTS
	 * Page-head............The main page header.
	 * Page-foot............The main page footer.
	 * Buttons..............Button elements.
	 *
	 * TRUMPS
	 * Text.................Text helpers.
	 */

Limite de 80 caractères par ligne quand c'est possible.

	/**
	 * I am a long-form comment. I describe, in detail, the CSS that follows. I am
	 * such a long comment that I easily break the 80 character limit, so I am 
	 * broken across several lines.
	 */

Un saut de ligne entre le bas de l'entête et la première déclaration.  
Cinq sauts de lignes à la fin d'une section.  
Deux sauts de lignes entre deux règles de même niveau dans la même section.
Un saut de ligne entre deux règles ascendant-descendant.


	.foo { }

	  .foo__bar { }

		.foo__bar--baz { }

		
	.foo--baz { }





	
	/**
	 * Commentaire
	 */

	.another-selector { }
	
Les sélécteurs liés au même module sur la même ligne :
 
	.foo, .foo--bar,
	.baz {
	  display: block;
	  background-color: green;
	  color: red;
	}
	
Les règles à une déclaration, si elles font partie d'un groupe de règles similaires, peuvent être déclarées sur une ligne et sans saut de ligne de séparation.

	.icon {
	  display: inline-block;
	  width:  16px;
	  height: 16px;
	  background-image: url(/img/sprite.svg);
	}

	.icon--home     { background-position:   0     0  ; }
	.icon--person   { background-position: -16px   0  ; }
	.icon--files    { background-position:   0   -16px; }
	.icon--settings { background-position: -16px -16px; }
	
Indenter les règles selon le niveau d'imbrication des éléments dans le DOM

	.foo { }

	  .foo__bar { }

		.foo__bar--baz { }
	

Aligner les déclarations communes :

	.foo {
	  -webkit-border-radius: 3px;
		 -moz-border-radius: 3px;
			  border-radius: 3px;
	}

	.bar {
	  position: absolute;
	  top:    0;
	  right:  0;
	  bottom: 0;
	  left:   0;
	  margin-right: -10px;
	  margin-left:  -10px;
	  padding-right: 10px;
	  padding-left:  10px;
	}
	
Côté HTML :
Séparer les classes de deux espaces, 
Mettre les classes sans rapport sur des lignes distinctes.

	<div class="media  media--large
				testimonial  testimonial--main">
				
Séparer de 5 retours à la ligne les blocs (blocs BEM) et d'une ligne les éléments imbriqués.


Commentaires
Éviter la pollution visuelle en écrivant trop de commentaires, ou des commentaires trop longs (cf. Clean code).
* clarifier les noms de classe peu parlants (idéalement on n'utilisera pas ou peu de noms peu parlants)
* éclaircir l'utilisation d'une technique peu courante (par exemple .bfc comme clearfix, ou margin-left: auto pour caler un bloc à droite)
* signaler les liens peu évidents (styles hérités beaucoup plus haut  / légués beaucoup plus bas)
* à quoi correspondent les valeurs - si ce n'est pas évident, par exemple width(100% - 20px) dont le 20px équivaut à la marge
* signaler l'importance d'une règle qui a l'air de ne servir à rien, au cas où un autre développeur serait tenté de le supprimer
* signaler un lien avec une déclaration issue d'un fichier séparée ("surcharge .btn dans _buttons.scss", "Les règles qui suivent étendent .btn")

// Dimensions of the @2x image sprite:
$sprite-width:  920px;
$sprite-height: 212px;

	/**
	 * 1. Default icon size is 16px.
	 * 2. Squash down the retina sprite to display at the correct size.
	 */
	.sprite {
	  width:  16px; /* [1] */
	  height: 16px; /* [1] */
	  background-image: url(/img/sprites/main.png);
	  background-size: ($sprite-width / 2 ) ($sprite-height / 2); /* [2] */
	}

	
Nommage
* classes ordinaires : en minuscule, mots séparés par un tiret
* classes modules : .module, .module__souscomposant
* classes état : .module--etat

Bien choisir le nom : 
* un nom décrivant le contenu de manière la plus floue possible, pour permettre sa réutilisation ailleurs : .masthead, .primary-nav, .btn-primary, .highlight-color…
* utiliser des noms répandus : https://github.com/bjankord/CSS-Components-Modifiers-And-Subcomponents-Collection/blob/master/components.css

* éviter d'ajouter inutilement de la spécificité
* éviter le sélécteur universel quand c'est possible

Astuce pour ajouter de la spécificité à une classe sans créer de dépendance avec une autre : l'accoler à elle-même :

	.site-nav.site-nav { }
	
Astuce pour séléctionner via un id tout en conservant la spécificité d'une classe :

	[id="third-party-widget"] { }
	
	
Pour étendre un objet, rester au même niveau de spécificité :

	.box {
	  display: block;
	  padding: 10px;
	}

	.box--large {
	  padding: 20px;
	}

On ajoutera ensuite à l'élément du DOM les deux classes (Composition over heritage)

Ne pas factoriser à outrance : si des règles n'ont rien à voir entre elles à part une déclaration, mieux vaut une répétition qu'un couplage illogique.
Si 2-3 règles réapparaîssent plusieurs fois par simple coincïdence, on peut éventuellement en faire un mixin.