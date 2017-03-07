Une checklist non exhaustive des points à prendre en compte lors du développement d'un site web. (en cours)
Largement basée sur une réponse collaborative maintenue par [Joel Coehoorn](https://twitter.com/jcoehoorn) sur [StackExchange](http://softwareengineering.stackexchange.com/questions/46716/what-technical-details-should-a-programmer-of-a-web-application-consider-before).

#Interface utilisateur
##Panel de test

**Dernière version stable des navigateurs suivants :**

* Windows : IE, IE Edge, Firefox, Chrome et Opera
* Mac : Safari, Firefox, Chrome et Opera
* Linux : Opera, Firefox, Chrome
* iOS : Safari Mobile et tablette, Chrome, Firefox et Opera Mini
* Android : Opera Mini, Chrome, Firefox, Android Browser

***

###1. Vérification du support des fonctionnalités HTML5 et CSS3 utilisées dans l'app
Quand : tout au long du développement : _avant_ d'implémenter ces services ou propriétés, à chaque ajout d'un code externe susceptible de dépendre de ces services ou propriétés, et à la fin du développement pour être sûr(e) que rien n'ait échappé à notre vigilance.  

**Information** : 
* [Caniuse](http://caniuse.com/) - La référence en termes d'information sur le support multi-navigateur des différentes fonctionnalités HTML et CSS. Le plus complet et détaillé.
* [HTML5 Please](http://html5please.com/) - Support HTML5 et CSS3, sous forme de liste. Le plus rapide à survoler.
* [Opera Mini Tips](https://operamini.tips/) - Liste des fonctionnalités non supportées par Opera Mini, et les alternatives.

**Autres outils** :  
* [Modernizr](https://modernizr.com/), pour offrir un fallback aux navigateurs n'implémentant pas lesdites fonctionnalités
* Tests fonctionnels (à venir)

###Vérification du rendu CSS sur le panel de test

#Sécurité
Log de la base de données (dernières requêtes, modifications SQL)  
Sauvegarde hebdomadaires   
Envoyer un mail d’alerte quand le lot est plus lourd que d’habitudes, quand beaucoup de requêtes post sont envoyées à la suite  
Conserver tous les logs sur trois mois  