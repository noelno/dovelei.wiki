ECMAScript : langage orienté-objet avec une organisation basée sur le prototype.  

# Objet
**Objet** : collection de propriétés avec un prototype qui est soit un objet, soit `null`.  

Chaque objet a une propriété interne `[[Prototype]]` qui contient une référence vers son prototype. Certains navigateurs implémentent la propriété __proto__ pour donner accès au prototype.  

# Prototype
**Prototype** : objet reçu par un autre objet à la création de ce dernier et par lequel peut être mis en place un système d'héritage par délégation.  

L'objet reçu peut être défini explicitement via `__proto__` ou `Object.create`, sinon par défaut il s'agira du même prototype que leur parent (typiquement `Function.prototype`)  

N'importe quel objet peut être le prototype de n'importe quel autre, et plusieurs objets peuvent avoir le même prototype.  

Lorsque l'on tente d'accéder à une propriété inexistante dans un objet, en ECMAScript l'implémentation regarde dans le prototype et remonte toute la chaîne jusqu'à ce qu'une propriété du même nom soit trouvée, ou à defaut retourne `undefined`.

Pour créer un objet vide, sans prototype : `Object.create(null);`  

Le prototype d'un objet peut être modifié à la volée : `Object.setPrototypeOf(monInstance,UnObjetDontJeSouhaiteRecupererLePrototype);`  

# Classe

