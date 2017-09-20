# Format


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
