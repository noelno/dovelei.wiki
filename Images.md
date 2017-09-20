# Format

On choisit un format en fonction de son rapport qualité d'image / poids.

Les formats d'images les plus légers ne sont pas des formats de fichiers mais du texte : svg, canvas, data-uri, voire du [CSS](https://css-tricks.com/examples/ShapesOfCSS/)… Cependant ces formats ont leurs limites, et s'utilisent généralement pour de petites images et/ou des formes simples, facilement vectorisables.

Les formats d'images traditionnels sont : 

* Photographies : .jpg
* Graphiques : .png ou .gif
* Image animée : .gif 

En ce qui concerne le .png, plusieurs modes existent, du plus léger au plus lourd : 

* Niveau de gris
* Couleurs RVB 
* Couleurs indexées
* Niveau de gris avec couche alpha
* Couleurs RVB avec couche alpha

Plusieurs algorithmes de compression existent. Ces algorithmes se basent sur les dégradés de cou

Des techniques consistant à : 
* posteriser l'image (réduire la palette de couleurs utilisées)
* fractionner l'image 

# Balisage

## canvas

## Figure

## SVG

## data-uri

## srcset / picture

## Choisir le balisage approprié

* Pas de responsive / largeur de conteneur fixe : `<img>`
* Très petites images (miniatures) : `<img>`
* Images vectorielles (logos, pictos…) : `<svg>`, `data-uri`
* Même image, différentes résolutions : `<img srcset="cat.jpg, cat-2X.jpg 2x">` ou `<img src="cat.jpg" srcset="cat-360.jpg 360w, cat-640.jpg 640w, cat-1280.jpg 1280w" sizes="(max-width: 480px) 100vw, (max-width: 480px) 100vw, (max-width: 900px) 33vw">`
* Image cadrée différemment selon les résolutions : `<picture>` et `<source>`
* Favicon : image .ico ou .png
* Image animée : image .gif ou `<canvas>`
