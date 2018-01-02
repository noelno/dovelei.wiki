**Pour une stratégie efficace de la protection des données des utilisateurs.**

# Note

L'origine de cette note est un article [[1]](https://www.miximum.fr/blog/web-sous-surveillance/) et une conférence [[2]](https://www.miximum.fr/blog/conf-pw-2017/) de Thibault Jouanic appelée « Anatomie d'une désintoxication au Web sous surveillance ».
Si le sujet vous intéresse, l'article et le transcript de la conférence sont à la fois drôles et bien écrits :
* https://www.miximum.fr/blog/web-sous-surveillance/
* https://www.miximum.fr/blog/conf-pw-2017/


# Pourquoi se préoccuper de la protection des données utilisateurs ? 

Réponse courte : **par éthique et par obligation légale**.

Réponse longue : de nombreux acteurs du web se font de l'argent en revendant entre-autres à des publicitaires des données personnelles d'utilisateurs, et ce plus ou moins à l'insu des utilisateurs. Ce n'est pas de la paranoïa, ces acteurs l'indiquent eux-mêmes au fin fond de leurs conditions d'utilisation que personne ne lit [[3]](https://tosdr.org/).

Les sites que nous créeons peuvent servir de vecteur de diffusion de ces informations si nous n'y prêtons pas attention.

Pour un site peu sensible où les utilisateurs ne renseignent aucune donnée personnelle, les conséquences se « limitent » à :
* la récupération de la configuration de l'utilisateur (appareil, navigateur utilisé…) [[4]](https://myshadow.org/fr/trace-my-shadow)
* l'espionnage du comportement de l'utilisateur (sites consultés, liens cliqués…)
* le matraquage publicitaire ciblé : l'utilisateur visite une fiche produit pour des baskets sur un site A, va sur un site B qui n'a aucun rapport (même pas un site marchand) et voit une publicité pour les baskets du site A. [[5]](http://adage.com/article/digitalnext/pants-stalked-web/145204/)
* et bien d'autres informations encore plus privées, récupérables par recoupement ou analyse de vos données. [[6]](https://www.miximum.fr/blog/web-sous-surveillance/#quelles-donnees-laissons-nous-trainer)

Pour les sites où des données plus sensibles sont récupérées, non seulement ces informations peuvent aussi être revendues, mais les conséquences peuvent être encore plus dramatiques si la base de données d'un site est compromise [[7]](https://wiki.laquadrature.net/PrivacyNightmare(fr)) [[8]](https://haveibeenpwned.com/).

Le premier risque est le vol de mot de passe. Un gros pourcentage d'utilisateurs utilisant le même mot de passe pour différents services, les pirates peuvent ensuite accéder à d'autres comptes de l'utilisateur, par exemple à la messagerie ou au compte Paypal [[9]](https://www.troyhunt.com/password-reuse-credential-stuffing-and-another-1-billion-records-in-have-i-been-pwned/).

Le second risque est la révélation publique des orientations, préferences, pratiques et/ou opinions de l'utilisateur qui une fois connues peuvent avoir des conséquences sur sa vie personnelle ou professionnelle : licenciement, renvoi d'un établissement scolaire, chantage, harcèlement, condamnation pénale, suicide… Internet n'oublie jamais et personne n'a « rien à cacher » [[10]](https://www.theguardian.com/technology/2016/feb/28/what-happened-after-ashley-madison-was-hacked) [[11]](http://jenairienacacher.fr/).

Dans le cadre du règlement européen sur la protection des données personnelles, les administrateurs de sites internet destinés à un public français ont un certain nombre d'obligations légales : 

* recueillir l'accord des utilisateurs avant de conserver leurs données, de déposer des cookies etc…
* préciser dans le détail la finalité du recueil de ces données
* recueillir uniquement les données qui sont nécessaires à l'accomplissement de cette finalité
* indiquer une durée de conservation des données
* informer les utilisateurs de leur droit d'accès, de modification et de suppression des informations collectées
* veiller à la sécurité des systèmes d'information (HTTPS, bases de données, emails…)
* assurer la confidentialité des données

Ne pas respecter ces impératifs coûte 1 500€ à la première infraction, 3 000€ aux suivantes. [[12]](https://www.service-public.fr/professionnels-entreprises/vosdroits/F24270)


# Comment ?

## À la conception

### Sensibiliser le client

Le chef de projet web doit aborder les problématiques de la conception centrée sur la vie privée des utilisateurs et ce dès le début du projet (par exemple à la revue de lancement). Un bref résumé de ce qui a été dit dans la partie précédente devrait suffire. Le site de la CNIL fournit aussi de bons briefs en fonction du type de client : 

* https://www.cnil.fr/fr/RGPD-quel-impact-pour-les-collectivites-territoriales (applicable au secteur non-marchand) [[13]](https://www.cnil.fr/fr/RGPD-quel-impact-pour-les-collectivites-territoriales)
* https://www.cnil.fr/fr/reglement-europeen-sur-la-protection-des-donnees-ce-qui-change-pour-les-professionnels (applicable au secteur marchand) [[14]](https://www.cnil.fr/fr/reglement-europeen-sur-la-protection-des-donnees-ce-qui-change-pour-les-professionnels)

Sensibiliser le client à cette problématique dès le début du projet est essentiel pour que celui-ci la prenne au sérieux, et oppose moins de résistance à recueillir le strict minimum de données personnelles et à utiliser moins de widgets espions.


### Orienter la demande

Toujours en début de projet le client formule sa demande, en décrivant notamment ses besoins et ses exigences.

Si le client demande expréssement de mettre en place des fonctionnalités de Google, Microsoft ou d'un autre géant du web, par exemple une carte Google Maps ou une vidéo intégrée YouTube, il est de la responsabilité du chef de projet de l'orienter immédiatement vers une alternative plus soucieuse de la vie privée de ses utilisateurs, par exemple un lien plutôt qu'une intégration directe, un lien vers OpenStreetMaps… 

Framasoft propose de nombreuses alternatives aux fonctionnalités Google : https://degooglisons-internet.org [[15]](https://degooglisons-internet.org) et https://framalibre.org/ [[16]](https://framalibre.org/)


### Connaître la finalité de la demande

Souvent les clients ont tendance à définir eux-mêmes une solution à un ou plusieurs problèmes qu'ils rencontrent, plutôt que de simplement expliquer leur problème et de laisser leurs utilisateurs et/ou des professionnels du numérique leur suggérer des solutions adéquates. 

Lorsque le client demande une fonctionnalité, il faut lui demander quelle est la finalité de cette demande. Si le but de tel formulaire est de récupérer les informations de contact de cette personne afin de pouvoir la contacter en cas d'urgence, il sera plus facile d'amener le client à se demander si stocker d'autres informations comme l' adresse personnelle de l'utilisateur est pertinent. 

« N'archiver que les données nécessaires » fait partie des obligations de la loi sur les données personnelles, et le délégué à la protection des données doit pouvoir en justifier à la CNIL. [[17]](https://www.cnil.fr/fr/verifier-la-pertinence-des-donnees)


### Auditer le système d'information existant

Où va l'information recueillie ? Si elle part par mail, va t-elle être transmise à un service sécurisé ou à une boîte Gmail, sachant que Google lit et analyse les mails de ses utilisateurs, et en garde une copie sur un de ses serveurs même après suppression de la boîte ? Sont-ils lus depuis un client de messagerie comme Thunderbird ? Un système de cryptage avec clé PGP est-il en place ?

Si l'information doit être exportée et traitée dans un tableur, va t-elle l'être dans Google Spreadsheet (et récupérée par Google une fois de plus ?), ou sur Microsoft Excel ? 
Les documents et pièces justificatives des utilisateurs sont t-il stockés sur un système de cloud comme OneDrive, Google Drive, Dropbox ?

Il faut procéder à un audit des logiciels par lesquels transiteront les données et proposer des solutions sécurisées. privacytools.io en offre une bonne liste [[18]](https://www.privacytools.id/) [[19]](https://www.reddit.com/r/privacytoolsIO/), et Framasoft propose des logiciels libres sur Framalibre.org [[16]](https://framalibre.org/). Cet audit pourra avoir lieu lors de la phase de recherche utilisateur, au moment de l'analyse organisationnelle.


### Définir un responsable

Qui traitera les demandes d'utilisateurs liées aux informations personnelles ? Qui sera le délégué à la protection des données ? Qui sera chargé de monitorer le site ? Cette décision peut être prise plus tard dans le projet mais il vaut mieux préparer le terrain en évoquant ces responsabilités le plus tôt possible.

Ces personnes devront suivre une formation à la protection des données afin qu'ils ne fassent pas de choses risquées comme se connecter à la boîte mail pro sur un réseau wifi public, ou transférer des messages confidentiels sur leur mail perso. 


### Définir les mesures d'audience

La plupart des mesures d'audience ne servent qu'à justifier le bien-fondé du projet : le nombre de visiteurs prouve au grand patron que le site est utilisé et qu'il ne faut donc pas supprimer le budget du site. Le client a t-il vraiment besoin d'en savoir plus ?

Le nombre de visites par page peut donner une indication sur ce qui intéresse le plus les utilisateurs, mais le client a t-il les moyens de modifier en conséquence la présentation du site une fois que celui-ci sera lancé ? Le client fera t-il usage de ces informations ?

Est-il vraiment utile de connaître le pourcentage d'utilisateurs utilisant un iPhone ou Windows 10 puisque le site est supposé être utilisable sous toutes les configurations ?

En fonction des réponses à ces questions, on peut décider de l'intérêt de mettre en place un outil de mesure d'audience. Soit on n'en met pas du tout, soit on en met un côté serveur uniquement (sans traceur JS) ou dans le pire des cas une solution comme Piwik.

Les indicateurs de réussite projet sont liés à la finalité de chaque fonctionnalité, et ne se limitent donc pas aux métriques par défaut des outils de mesure d'audience. 
Par exemple si la finalité d'un formulaire de contact est de réduire le nombre d'appel sur la ligne téléphonique du standard, il faudrait idéalement mesurer le nombre d'appels du standard (facture détaillée à l'appui ou par décompte manuel) et le nombre de messages envoyés à partir de ce formulaire (compteur PHP). Aucun outil de mesure d'audience web ne peut mesurer cela.


### Lister les événements à surveiller

Identifier les vecteurs de risques de piratage (principalement les formulaires de contact) afin de prévoir durant le développement des systèmes de surveillance de ceux-ci.

* un nombre de connexions anormalement élevé en provenance de la même IP (plus d'une requête par seconde)
* un nombre de connexions anormalement élevé d'IP différentes ciblant la même page
* l'utilisation d'un formulaire (contact, recherche etc…)
* une connexion en provenance de l'étranger (si le site s'adresse à un public local type site de mairie)
* les connexions identifiées, et les potentielles actions à risque (a modifié des informations dans un formulaire, a supprimé son compte…)
* un changement dans le code source du site
* une indisponibilité du site

Définir dans un plan quelles informations sont les plus critiques, la fréquence à laquelle on doit les connaître, et par quel moyen elles nous sont transmises :

* indisponibilité du site : SMS + mail à la boîte alerte@monentreprise.com + notification dans le channel #critique Slack
* changement dans le code source : channel #watch
* connexion en provenance de l'étranger : channel #watch
* envoi d'un mail via le site : channel #activites


### Sensibiliser l'utilisateur

Les utilisateurs ne se rendent pas forcément compte de l'ampleur de la surveillance qu'ils subissent, jusqu'au jour où ils sont victimes d'une fuite de données. C'est aux créateurs du site, et plus spécifiquement aux designers, de les informer de leurs droits de façon suffisamment claire et « humaine » pour que l'utilisateur ne zappe pas l'information.

* les mails automatiques du formulaire de contact peuvent comporter en pied de page des rappels pour le service qui traite ces mails : « Ce message contient des données personnelles, il est donc confidentiel. Ne transférez pas ces informations et supprimez ce message une fois le traitement terminé. »

* un message peut apparaître dans le formulaire lorsque l'utilisateur fournit une adresse mail : « Sachez qu'en utilisant une boîte mail X vous accordez à l'entreprise Y le droit de lire vos emails. Nous ne pouvons donc pas garantir la confidentialité de nos échanges. En savoir plus. » X et Y dépendent de l'adresse email saisie, et « En savoir plus » pointe sur une page informative.

* des messages informatifs au niveau du formulaire d'inscription : information sur le droit d'accès, modification, rectification et suppression des informations personnelles

* d'autres systèmes d'authentification qu'identifiant + mot de passe complexe : code à usage unique ou lien avec token unique envoyé directement à l'utilisateur, appairage avec un appareil spécifique, systèmes biométriques (reconnaissance vocale, faciale, des pupilles, empreintes digitales)… [[20]](https://www.smashingmagazine.com/2016/06/the-current-state-of-authentication-we-have-a-password-problem/) [[21]](https://youtu.be/DD-8WjC79yQ?t=39m17s)

* une page récapitulative de toutes les mesures prises pour protéger la vie privée des utilisateurs du site (page « Vie privée »)

* si le sujet du site est particulièrement critique, des conseils pour masquer ses traces. 

Éviter à tout prix de pondre des messages-type du style « Conformément à la loi Informatiques et Libertés vous disposez d'un droit de modification… » et des pavés juridiques indigestes.


### Définir la criticité des informations stockées

Dans les cas les plus critiques (question de vie ou de mort), il sera plus prudent de laisser un expert de la sécurité s'occuper du choix et de configuration du serveur. Le client doit le compter dans le budget.


### Recueillir l'accord du client pour les tests de pénétration

Les personnes en charge du traitement doivent être formées à la détection de tentatives de piratage et d'ingénieurie sociale. Avec le temps elles peuvent oublier ce qu'elles ont appris, ou être remplacées par des personnes qui n'ont pas suivi la formation.

Ces personnes doivent donc être testées ponctuellement. Elles doivent être informées à l'avance qu'elles seront testées à n'importe quel moment, et à quelle fréquence. Ces tests étant volontairement basés sur la tromperie et sur l'accès non autorisé, il faut obtenir une autorisation signée du client pour y procéder. 


## Au développement

### Auto-héberger ses solutions

Google, Amazon, Microsoft fournissent __gratuitement__ bon nombre de fonctionnalités utiles pour les développeurs : Google Analytics, Google Fonts, Intégration de lecteur vidéo YouTube, intégration de feuilles de calcul Spreadsheet, sondages Google Forms, les CDN Google API, les boutons de partage Facebook et Twitter, Google Firebase… 

En réalité aucune de ces fonctionnalités n'est gratuite, on paie avec les données de nos utilisateurs : « Si c'est gratuit, c'est que vous êtes le produit. »

Plutôt que d'utiliser allègrement ces services qui certes nous facilitent bien la vie en tant que développeur mais nous posent un sérieux problème éthique, il serait plus judicieux d'auto-héberger ses propres solutions : héberger ses assets et vidéos plutôt que de passer par un CDN ou par Google Fonts, utiliser Piwik plutôt que Google Analytics, ElasticSearch plutôt que Google GSE, OwnCloud plutôt que Dropbox…

On a déjà évoqué plus haut les alternatives à Google de Framasoft [[15]](https://degooglisons-internet.org). Thibault Jouannic propose d'autres alternatives dans son transcript de « Désintoxication au web sous surveillance » [[2]](https://www.miximum.fr/blog/conf-pw-2017/), par exemple Kibana et Logstash comme outil de mesure d'audience. 


### Respecter le choix des utilisateurs 

Une des règles les plus importantes de la protection de la vie privée dès la conception est de ne rien faire sans le consentement express de l'utilisateur. Concrètement le tracking devrait être désactivé par défaut, et activé uniquement si l'utilisateur clique sur « J'accepte ». [[22]](https://www.cnil.fr/fr/site-web-cookies-et-autres-traceurs) De plus en plus de sites contournent cette contrainte avec une règle d'accord tacite (si l'utilisateur continue à naviguer sur le site c'est qu'il est d'accord pour être tracé), ce qui en plus de ne pas être très éthique, est plus ou moins légal.

Dans les navigateurs modernes il est possible d'activer ou non l'option « Do Not Track », qui indique que l'utilisateur ne souhaite pas être suivi par des logiciels espions. La propriété JavaScript `navigator.doNotTrack` vaut 1 si cette option est activée, et les requêtes client contiennent une entête "DNT" valant 1. [[23]](https://davidwalsh.name/detect-track-javascript) 

Si le client a insisté pour installer Google Analytics ou un autre widget espion, ou même qu'il a clairement fait comprendre qu'il se moquait éperdument des questions de vie privée, la moindre des choses est de laisser désactivés les widgets espions quand doNotTrack est activé.

De la même façon lorsqu'un bloqueur de publicité est activé, plutôt que d'opter pour un barrage total (forcer l'utilisateur à désactiver son bloqueur de publicité pour accéder au contenu du site), laisser l'utilisateur accéder au site, et afficher éventuellement un message suggérant à l'utilisateur de faire un don ou d'ajouter le site en liste blanche du bloqueur.


### Sécuriser le code source

Si un pirate parvient à gagner l'accès au système de fichiers du site, il peut récupérer les clés d'accès à la base de données du site et donc à toutes les informations utilisateurs qui y sont stockées.

Il existe de très nombreuses recommandations pour sécuriser une application PHP. Le plus gros des recommandations tourne autour de la limitation et de la vérification des informations utilisateurs entrantes, de la sécurisation des formulaires, en particulier des formulaires d'authentification, et de l'utilisation de PDO pour éviter les injections SQL.

* une liste des points à vérifier avant de mettre son site en production (aller à la partie « Security ») : https://softwareengineering.stackexchange.com/questions/46716/what-technical-details-should-a-programmer-of-a-web-application-consider-before [[24]](https://softwareengineering.stackexchange.com/questions/46716/what-technical-details-should-a-programmer-of-a-web-application-consider-before)
* les faiblesses du PHP et comment limiter les risques inhérents à ce langage :  https://www.owasp.org/index.php/PHP_Security_Cheat_Sheet [[25]](https://www.owasp.org/index.php/PHP_Security_Cheat_Sheet) et les commentaires http://php.net/manual/en/security.php [[26]](http://php.net/manual/en/security.php)
* utiliser PDO correctement : https://phpdelusions.net/pdo [[27]](https://phpdelusions.net/pdo)
* le guide définitif de l'authentification web : https://stackoverflow.com/questions/549/the-definitive-guide-to-form-based-website-authentication [[28]](https://stackoverflow.com/questions/549/the-definitive-guide-to-form-based-website-authentication)
 
Un site peut aussi être piraté côté client, en JavaScript : du code vérolé peut être injecté dans les pages du front-office afin de récupérer des informations personnelles et des cookies. Ce risque peut être considérablement réduit en utilisant correctement un Content Security Policy et en échappant toute saisie utilisateur côté serveur avec `htmlspecialchars()`. 

* un guide général : https://en.wikibooks.org/wiki/Web_Application_Security_Guide/Checklist [[29]](https://en.wikibooks.org/wiki/Web_Application_Security_Guide/Checklist)
* une liste des failles exploitables côté front lorsque du code HTML étranger peut être inséré : https://html5sec.org/ [[30]](https://html5sec.org/)
* introduction et guide d'installation CSP : https://openweb.eu.org/articles/content-security-policy [[31]](https://openweb.eu.org/articles/content-security-policy)


### Sécuriser les communications

Installer un certificat et mettre en place les redirections HTTPS pour que les informations saisies dans les formulaires ne transitent plus en clair.

* le guide d'installation HTTPS et des principales entêtes de sécurité : https://www.alsacreations.com/article/lire/1723-tour-horizon-https-et-en-tetes-de-securite.html [[32]](https://www.alsacreations.com/article/lire/1723-tour-horizon-https-et-en-tetes-de-securite.html)
* l'outil de vérification HTTPS + entêtes de sécurité  : http://observatory.mozilla.org/ [[33]](http://observatory.mozilla.org/)
* une liste détaillée des entêtes de sécurité : https://wiki.mozilla.org/Security/Guidelines/Web_Security [[34]](https://wiki.mozilla.org/Security/Guidelines/Web_Security)


### Crypter les informations

Toutes les informations sensibles doivent être cryptées avant d'être stockées dans la base. Le mot de passe doit être haché et salé.
Ainsi, si malgré toutes les précautions prises plus haut un pirate arrive à accéder à la base de données, les données seront inutilisables sans les clés de cryptage, et le mot de passe sera irrécupérable (on peut décrypter des données mais pas les « déhacher » ). 

Le cryptage peut se faire au niveau du code ou au niveau de la base de données (Maria DB a des fonctions de cryptage).

Le cryptage de mail se fait au niveau du code : https://docstore.mik.ua/orelly/webprog/pcook/ch14_12.htm (clé GPG nécessaire) [[35]](https://docstore.mik.ua/orelly/webprog/pcook/ch14_12.htm)

Les fichiers de sauvegarde doivent être cryptés et enregistrés sur un espace de stockage certifié sans espionnage et/ou auto-hébergé.


### Préparer les sauvegardes

Le système de sauvegarde conserve des sauvegardes sur 3 mois de toutes les données du serveur. Étant donné qu'il s'agit de sauvegardes complètes, les clés de hachage et les codes de connexion sont compris dedans. Le fichier de sauvegarde doit donc être crypté et stocké en sécurité, par exemple sur un OwnCloud auto-hébergé.

Les modifications du code source sont sauvegardées dans l'historique des commits Gitlab. Avoir le code source sur un dépôt distant permet notamment d'avoir un point de comparaison entre le code source de production et le code source du dépôt, et de déclencher l'alerte quand le code source est différent.

Un dump complet de la base de données est généré tous les jours, et les dumps complets plus vieux de sept jours sont supprimés. Un utilisateur demandant d'être supprimé disparaît donc totalement du site en sept jours. Par contre des dumps partiels, sans information personnelle, sont générés et conservés plus longtemps.


### Séparer les informations sensibles du reste

Les informations les plus sensibles type identifiants de connexion à la base de données et clés de hachage doivent rester en dehors de la racine du site web. Il est possible par exemple de déplacer le contenu du wp-config.php d'un site Wordpress hors de la racine. [[36]](https://wordpress.stackexchange.com/questions/58391/is-moving-wp-config-outside-the-web-root-really-beneficial)

Pour les données les plus à risque, un niveau de sécurité supplémentaire consisterait à stocker dans une base de données séparée, sur un autre serveur, les informations permettant d'identifier la personne (nom, prénom, adresse email). Évidemment cette base aurait des clés de cryptage différentes et des identifiants d'accès différents.

Pour les adresses mails de l'équipe, n'utiliser que les alias et garder les adresses principales privées.


### Préparer la surveillance

Configurer les journaux (logs), et leur suppression automatique au bout de six mois.

La CNIL spécifie qu'il faut au moins les logs de connexion des utilisateurs authentifiés : chaque connexion avec des identifiants au site, au FTP et au SFTP doivent être répertoriées dans un log, avec au minimum identifiant, date et heure de connexion, date et heure de déconnexion et éventuelles actions sensibles. Ces logs ne doivent pas être conservés plus de six mois. [[37]](https://www.cnil.fr/fr/securite-tracer-les-acces-et-gerer-les-incidents)

Il n'est pas toujours possible de lire des logs tous les jours. Par contre il est possible d'utiliser Slack ou Zulip comme outil de monitoring des sites dont on a la charge. Gitlab et Github intègrent un système d'événement qui permettent notamment d'envoyer une notification à Slack ou à Zulip quand il se passe quelque chose. 

Monolog PHP est un outil PHP qui permet de créer des journaux d'événement sous de nombreuses formes, notamment par courrier, SMS, notification Slack… durant l'exécution d'un script PHP [[38]](https://github.com/Seldaek/monolog).

Au passage s'il y a des métriques à récupérér, par exemple le nombre de mails envoyés ce mois-ci à partir d'un formulaire de contact, ou un rapport détaillé mensuel des visites, c'est le bon moment pour les mettre en place côté serveur et côté Slack, via des notifications et un bot Slack qui permettra de connaître ces valeurs à n'importe quel moment.

Par contre Slack accède lui aussi aux données et il y a fort à parier qu'il les conserve plus de six mois, même lorsqu'on tente de les supprimer. Donc ne rien mettre de privé dans le texte des notifications Slack : « Un utilisateur vient de se connecter » suffira. Zulip Community n'a pas cette contrainte.


### Sécuriser le Gitlab

Le serveur d'intégration continue doit être inaccessible à l'extérieur de l'équipe de développement. Si des hackers arrivent à y accéder ils auront accès au code source de l'application, et pourront plus facilement trouver des failles voire des identifiants.

Rappelons au passage l'importance de ne pas commiter de fichiers de configuration contenant des informations sensibles comme des clés et des mots de passe.

## En production

### Effacer les données

Toutes les données personnelles ont une date de péremption qui a été déterminée lors de la phase de conception.

Lorsqu'un utilisateur demande à être supprimé de la base, il en est supprimé immédiatement, et disparaît des sauvegardes au bout d'une semaine.
Les personnes traitant les mails doivent les supprimer progressivement.


### Former et tester les gestionnaires du site

Le maillon faible d'un système de sécurité est souvent l'humain. Un humain peu au fait des problématiques de sécurité va ouvrir des pièces jointes vérolées, envoyer des mots de passe par mail, se faire avoir par des tentatives de phising… 

Les personnes qui traitent ces données doivent non seulement être formées aux pratiques les plus courantes d'ingénieurie sociale [[39]](https://lifehacker.com/5933296/how-can-i-protect-against-hackers-who-use-sneaky-social-engineering-techniques-to-get-into-my-accounts), mais aussi être régulièrement testées (si le client a donné son accord).  


### Demander un audit

En plus de tester les personnes il faudra tester le site et ses failles. Si le client a accepté de recourir à un hacker éthique pour tester le site, lancer l'audit, puis corriger les failles trouvées.


### Connaître ses droits

Connaître les procédures légales en cas de demande d'informations personnelles par les autorités permet de ne pas se faire avoir en révélant des informations sans y être légalement contraint. Ne faites pas aveuglément confiance aux autorités, la police n'est pas forcément fair-play et use parfois de manipulation et de mensonge pour obtenir les informations qui l'intéresse.

Les autorités françaises ont le droit de demander des informations personnelles d'un utilisateur sur requête écrite d'un agent assermenté, ou l'accès à un système / les clés de cryptage sur ordonnance d'un juge. Si la personne n'est pas un tiers autorisé ou n'a pas d'ordonnance / de demande écrite il ne faut donner aucune information. Dans le doute, demander conseil à un avocat.

### Traiter en urgence les failles découvertes

Une faille est une bombe à retardement. Si un utilisateur signale une faille de sécurité, il faut la combler dans les plus brefs délais. Beaucoup de sites d'entreprise se font hacker suite à des failles de sécurité qui leur avaient pourtant été signalées des semaines voire des mois à l'avance.

## Quand c'est trop tard

Les petits hackers (« script kiddies ») s'attaquent à n'importe quel site avec une faille apparente tombé dans leur radar. Avec les mesures de sécurité prises plus haut, il y a peu de chances qu'un script kiddie parvienne à hacker le site, et même s'il le fait il ne va pas forcément s'embếter à remonter jusqu'à la base de données. Défacer la page d'accueil et/ou prendre le contrôle du serveur lui suffira.

Par contre si une équipe de hackers expérimentés prennent spécifiquement pour cible le site, il faut se préparer au pire : tous les jours de nouvelles failles logicielles sont découvertes et exploitées par des hackers, d'anciennes failles sont justes patchées et pas corrigées, voire pas encore découvertes. Si des firmes investissant des millions dans leur sécurité se font hacker, ce n'est pas un petit site qui va leur résister. Aucun système n'est infaillible.


### Assurer la communication de crise

Faire une analyse post-mortem des logs et des fichiers du serveur pour identifier comment les hackers ont pu s'introduire. Prendre les mesures nécessaires pour combler la brèche.

Avertir immédiatement les utilisateurs que leurs informations ont été compromises. Si le mot de passe a fuité, leur spécifier de changer le mot de passe dans tous les services où celui-ci est utilisé. Les informer sans jargon de ce qui est arrivé, et des mesures prises pour que cela n'arrive plus. Troy Hunt, auteur du site haveibeenpwned a fait un article détaillé avec des exemples réels : https://www.troyhunt.com/data-breach-disclosure-101-how-to-succeed-after-youve-failed/. [[40]](https://www.troyhunt.com/data-breach-disclosure-101-how-to-succeed-after-youve-failed/)


### Avertir les utilisateurs d'une requête gouvernementale

Certains sites mettent en place un « Warrant Canary », c'est-à-dire un texte qui informe l'utilisateur qu'à ce jour le site n'a pas communiqué d'informations sur ses utilisateurs aux autorités. 

Aux États-Unis lorsque les autorités exigent que le gestionnaire d'un site fournisse des informations privées sur leurs utilisateurs, ils peuvent aussi interdir au gestionnaire de révéler aux utilisateurs qu'il y a eu requête et révélation d'informations. Le « Warrant Canary » est une astuce pour contourner cette interdiction : la loi interdit à l'administrateur de révéler qu'il y a eu visite, mais pas qu'il n'y a pas eu visite. Il suffit simplement de mettre en place dès le début un message disant « Aujourd'hui à telle date il n'y a jamais eu aucune requête du gouvernement pour avoir accès à vos données personnelles », de l'actualiser tous les jours, et le jour où le gouvernement contacte l'administrateur, de ne plus actualiser le « Warrant Canary ». Pas sûr cependant que l'astuce fonctionne en pratique. [[41]](https://www.eff.org/deeplinks/2014/04/warrant-canary-faq)


# Sources
1. https://www.miximum.fr/blog/web-sous-surveillance/ | Article de Thibault Jouannic « Anatomie d'une désintoxication au Web sous surveillance »
2. https://www.miximum.fr/blog/conf-pw-2017/ | Transcript de la conférence de Thibault Jouanic « Anatomie d'une désintoxication au Web sous surveillance »
3. https://tosdr.org/ | Conditions d'utilisation des services en ligne les plus connus : Google, Facebook, Amazon, Instagram, Spotify…
4. https://myshadow.org/fr/trace-my-shadow | Outil listant votre empreinte internet, c'est-à-dire les informations personnelles que vous laissez en naviguant sur le web, en utilisant certaines applications mobiles.
5. http://adage.com/article/digitalnext/pants-stalked-web/145204/ | Un journaliste raconte comment après avoir affiché la page article d'un pantalon sur Zappos, des publicités pour des pantalons ont commencé à apparaître sur plusieurs autres sites visités ensuite.
6. https://www.miximum.fr/blog/web-sous-surveillance/#quelles-donnees-laissons-nous-trainer | Une liste poussée des informations de l'utilisateur récupérables
7. https://wiki.laquadrature.net/PrivacyNightmare(fr) | Liste non exhaustive de fuites de données survenues
8. https://haveibeenpwned.com/ | Outil permettant de vérifier si son adresse mail ainsi que d'autres informations ont été compromises dans une fuite de données.
1. https://www.troyhunt.com/password-reuse-credential-stuffing-and-another-1-billion-records-in-have-i-been-pwned/ | Risques liés à la réutilisation de mots de passes
9. https://www.theguardian.com/technology/2016/feb/28/what-happened-after-ashley-madison-was-hacked | Les conséquences du piratage du site Ashley Madison : chantages, divorces, suicides…
10. http://jenairienacacher.fr/ | Pourquoi l'argument « Je n'ai rien à cacher donc ce n'est pas grave si le net nous espionne » n'est pas valide
11. https://www.service-public.fr/professionnels-entreprises/vosdroits/F24270 | Les peines encourues pour les organisations ne respectant pas la loi sur le traitement des données à caractère personnel
12. https://www.cnil.fr/fr/RGPD-quel-impact-pour-les-collectivites-territoriales | La loi européenne sur la protection des données, appliquée au secteur public
13. https://www.cnil.fr/fr/reglement-europeen-sur-la-protection-des-donnees-ce-qui-change-pour-les-professionnels | La loi européenne sur la protection des données, appliquée aux entreprises
14. https://degooglisons-internet.org/alternatives | Alternatives aux logiciels Google
15. https://framalibre.org/ | Annuaire de logiciels libres
16. https://www.cnil.fr/fr/verifier-la-pertinence-des-donnees | Fiche CNIL « Vérifier la pertinence des données »
17. https://www.privacytools.io/ | Condensé de recommandations pour une navigation anonyme et/ou confidentielle
18. https://www.reddit.com/r/privacytoolsIO/ | Actualité des outils et techniques pour une navigation anonyme et/ou confidentielle
19. https://www.smashingmagazine.com/2016/06/the-current-state-of-authentication-we-have-a-password-problem/ | Récapitulatif des solutions d'authentification existantes, classées par facilité d'implémentation, par niveau de sécurité et par facilité d'utilisation
20. https://youtu.be/DD-8WjC79yQ?t=39m17s | Conférence de Luke Wroblewski sur le mobile. À partir de 39:17 sont évoquées des solutions alternatives aux méthodes d'authentification classiques
21. https://www.cnil.fr/fr/site-web-cookies-et-autres-traceurs | Cookies & Traceurs : ce que dit la loi
22. https://davidwalsh.name/detect-track-javascript | Do Not Track
23. https://softwareengineering.stackexchange.com/questions/46716/what-technical-details-should-a-programmer-of-a-web-application-consider-before | Checklist de ce que les programmeurs d'une application doivent vérifier avant la mise en ligne
24. https://www.owasp.org/index.php/PHP_Security_Cheat_Sheet | Fiche sécurité PHP
25. http://php.net/manual/en/security.php | Conseils de sécurisation PHP (voir aussi les commentaires)
26. https://phpdelusions.net/pdo | Guide d'utilisation de PDO
27. https://stackoverflow.com/questions/549/the-definitive-guide-to-form-based-website-authentication | The definitive guide to form-based website authentification
28. https://en.wikibooks.org/wiki/Web_Application_Security_Guide/Checklist | Web Application Security Checklist
29. https://html5sec.org/ | HTML5 Security Cheatsheet
30. https://openweb.eu.org/articles/content-security-policy | Article « Content Security Policy » sur Open Web
31. https://www.alsacreations.com/article/lire/1723-tour-horizon-https-et-en-tetes-de-securite.html | Article « Tour d'horizon HTTPS et en-têtes de sécurité » sur Alsacréations
32. http://observatory.mozilla.org/ | Outil de configuration des entêtes de sécurité Mozilla Observatory
33. https://wiki.mozilla.org/Security/Guidelines/Web_Security | Liste détaillée des entêtes de sécurité
34. https://docstore.mik.ua/orelly/webprog/pcook/ch14_12.htm | Mail crypté
35. https://wordpress.stackexchange.com/questions/58391/is-moving-wp-config-outside-the-web-root-really-beneficial | Est-il utile de déplacer wp-config hors de la racine du site ?
36. https://www.cnil.fr/fr/securite-tracer-les-acces-et-gerer-les-incidents | Fiche CNIL « Sécurité : Tracer les accès et gérer les incidents »
37. https://github.com/Seldaek/monolog | Monolog sur Github
38. https://lifehacker.com/5933296/how-can-i-protect-against-hackers-who-use-sneaky-social-engineering-techniques-to-get-into-my-accounts | Quelques pratiques d'ingénieurie sociale
1. https://www.troyhunt.com/data-breach-disclosure-101-how-to-succeed-after-youve-failed/ | Comment communiquer après la découverte d'une fuite de données
39. https://www.eff.org/deeplinks/2014/04/warrant-canary-faq | FAQ « Warrant Canary »