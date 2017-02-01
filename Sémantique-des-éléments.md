Mémo des éléments à utiliser pour contenir un certain type de données.

## Sections
* `<section>` : regroupement thématique. Assez générale, peut-être utilisée aussi bien pour des ensembles d'articles que pour un simple titre + paragraphe. Le titre est essentiel à la sémantique de la section (cf. page [[Sections]]).
* `<article>` : regroupement thématique se suffisant à lui-même, qui peut être récupéré hors du site dans un flux RSS sans perdre son sens : articles, previews/extraits d'articles, objets media, commentaires... Le titre est essentiel à la sémantique de la section (cf. page [[Sections]]).
* `<header>` : entête du site, de section ou d'article. Peut englober un titre, des métadonnées, une navigation locale, une table des matières… Doit être le premier enfant de l'élément qui l'englobe.
* `<footer>` : pied de page du site ou d'article (englobe des métadonnées complémentaires comme les étiquettes, la catégorie, le nombre de commentaires)… Doit être le dernier enfant de l'élément qui l'englobe.
A noter qu'il peut y avoir un `<header>` sans nécessairement qu'il y ait un `<footer>` et vice-versa.
* `<nav>` : navigation (svt header et footer)
aside : globalement - définition, biographie, glossaire, chronologie, autre éclaircissement, astuce, note... localement - citation, remarque, ressources complémentaires...
* `<address>` : informations de contact relatives à l'auteur du contenu de la section, ou au site dans son entièreté.
* `<h1>` à `<h6>` : plusieurs hiérarchies de titres sont possibles, tant qu'elles portent chacune sur une section différente.

## Phrasé
* `<ul><li>` : entrées d'un menu, d'un fil d'Ariane, d'une liste des réseaux sociaux...

## Phrasé
* `<abbr>` : abréviation. 
* `<cite>` : titre d'une « œuvre de l'esprit » : titre d'un livre, d'un poème, d'un essai, d'un article de presse, d'une oeuvre d'art, d'une pièce de théâtre, d'une affaire juridique, d'un logiciel, d'un script, d'un film, d'une série télé, d'un jeu, d'un spectacle, d'une **page web** etc...
* `<small>` : petits caractères (= conditions) : copyright, mentions légales, licence et attribution, avertissement, précision sur ce qui est inclus ou non dans le prix...
* `<time>` : date et/ou heure. Utilisé dans un élément `<article>` avec l'attribut pubdate, elle devient la date de publication de l'article.
* `<q>` : citation.