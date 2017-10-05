# Site study
https://www.mozilla.org/en-US/firefox/56.0/whatsnew/?oldversion=55.0.3
C'est la page qui s'affiche une fois la mise à jour du navigateur effectuée.

Il existe plusieurs versions de cette page, en plusieurs langues. 
Chaque version alternative est listée dans l'entête sous forme d'un élément link, avec un attribut rel="alternate" et un autre attribut hreflang="" pour spécifier la langue du lien.
La page canonique (version américaine) figure en haut de cette liste avec un attribut rel="canonical".
On remarquera que bien que l'url de la page en cours contienne un paramètre ("oldversion"), ce paramètre n'a pas été repris dans l'url canonique ou dans les versions alternatives. On peut supposer que ce paramètre n'a aucune incidence sur le contenu ou la présentation de la page, et sert uniquement à des fins statistiques.


    <link rel="canonical" hreflang="en" href="https://www.mozilla.org/en-US/firefox/56.0/whatsnew/">
    <link rel="alternate" hreflang="x-default" href="https://www.mozilla.org/en-US/firefox/56.0/whatsnew/">
    <link rel="alternate" hreflang="bg" href="https://www.mozilla.org/bg/firefox/56.0/whatsnew/" title="Български">
	<link rel="alternate" hreflang="fa" href="https://www.mozilla.org/fa/firefox/56.0/whatsnew/" title="فارسی">
	<link rel="alternate" hreflang="fr" href="https://www.mozilla.org/fr/firefox/56.0/whatsnew/" title="Français">

On remarquera aussi que de tous les métas de l'entête du site, seuls les assets (js, css, favicons) ont des adresses relatives. C'est parce qu'il est impératif de déclarer l'url complète (absolue) des versions canoniques et alternatives, protocole inclus.
	
L'indexation de la page est bloquée par <meta name="robots" content="noindex">

Les developpeurs se sont permis de charger du JS directement après <meta charset="utf-8">, et avant même le <title>. 
Le fichier pèse seulement 6ko, suffisamment peu pour être chargé dès la connexion établie (14kb environ selon le critical rendering path de Bocoup). 
Plusieurs fichiers js utilitaires y sont concaténés et minifiés. https://github.com/mozilla/bedrock/tree/master/media/js/base


## Structure globale
<html class="windows x86 no-js" lang="en" dir="ltr">

## Metas
Indexation bloquée grâce à <meta name="robots" content="noindex">


	<meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="robots" content="noindex">

    <title>Firefox is up to date</title>
    <meta name="description" content="Built for speed. Primed for performance.">
	
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="Mozilla">
    <meta property="og:locale" content="en_US">
    <meta property="og:url" content="https://www.mozilla.org/en-US/firefox/">
    <meta property="og:image" content="https://www.mozilla.org/media/img/firefox/template/page-image.af8027a425de.png">
    <meta property="og:title" content="See what’s new with Firefox">
    <meta property="og:description" content="Faster, more responsive and powerfully private. Check out the latest from the browser that has your back.">
    <meta property="fb:page_id" content="14696440021">
    <meta name="twitter:card" content="summary">
    <meta name="twitter:site" content="@firefox">
    <meta name="twitter:domain" content="mozilla.org">
    <meta name="twitter:app:name:googleplay" content="Firefox">
    <meta name="twitter:app:id:googleplay" content="org.mozilla.firefox">
    <meta name="twitter:app:name:iphone" content="Firefox">
    <meta name="twitter:app:id:iphone" content="989804926">
    <meta name="twitter:app:name:ipad" content="Firefox">
    <meta name="twitter:app:id:ipad" content="989804926">
	
    <link rel="apple-touch-icon" type="image/png" sizes="180x180" href="/media/img/firefox/ios-icon-180.7a8401f21915.png">
	
    <link rel="icon" type="image/png" sizes="196x196" href="/media/img/firefox/favicon-196.223e1bcaf067.png">
    <link rel="shortcut icon" href="/media/img/firefox/favicon.dc6635050bf5.ico">
    <link rel="canonical" hreflang="en" href="https://www.mozilla.org/en-US/firefox/56.0/whatsnew/">
    <link rel="alternate" hreflang="x-default" href="https://www.mozilla.org/en-US/firefox/56.0/whatsnew/">
    <link rel="alternate" hreflang="bg" href="https://www.mozilla.org/bg/firefox/56.0/whatsnew/" title="Български">
	<link rel="alternate" hreflang="fa" href="https://www.mozilla.org/fa/firefox/56.0/whatsnew/" title="فارسی">
	<link rel="alternate" hreflang="fr" href="https://www.mozilla.org/fr/firefox/56.0/whatsnew/" title="Français">