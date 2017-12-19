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

Lorsque plusieurs objets partagent le même état initial et les mêmes comportement, on dit qu'ils appartiennent à la même classification.  
Une **classe** est une configuration définissant l'état initial et le comportement de ses instances.  

Le moyen le plus simple de mettre en place l'héritage en JS est de créer un objet qui servira de prototype à plusieurs autres, et de l'affecter à la propriété __proto__ des héritiers.

```javascript
// Generic prototype for all letters.
let letter = {
  getNumber() {
    return this.number;
  }
};
 
let a = {number: 1, __proto__: letter};
let b = {number: 2, __proto__: letter};
// ...
let z = {number: 26, __proto__: letter};
 
console.log(
  a.getNumber(), // 1
  b.getNumber(), // 2
  z.getNumber(), // 26
);
```

Le **sucre syntaxique** Class, disponible depuis ES6 (donc incompatible IE) permet d'implémenter ce système avec une syntaxe plus légère et plus esthétique. C'est d'ailleurs la définition d'un sucre syntaxique : offrir une alternative plus esthétique à une construction.

```javascript
class Letter {
  constructor(number) {
    this.number = number;
  }
 
  getNumber() {
    return this.number;
  }
}
 
let a = new Letter(1);
let b = new Letter(2);
// ...
let z = new Letter(26);
 
console.log(
  a.getNumber(), // 1
  b.getNumber(), // 2
  z.getNumber(), // 26
);
```

Une classe contient une fonction constructrice et un prototype. new Objet construit l'objet en lui attribuant des propriétés de base, et lui attribue aussi un prototype. 
Avant l'existence de l'abstraction Class, on faisait comme ceci : 

```javascript
function Letter(number) {
  this.number = number;
}
 
Letter.prototype.getNumber = function() {
  return this.number;
};
 
let a = new Letter(1);
let b = new Letter(2);
// ...
let z = new Letter(26);
 
console.log(
  a.getNumber(), // 1
  b.getNumber(), // 2
  z.getNumber(), // 26
);
```

À noter que la propriété `Letter.prototype` n'a rien à voir avec `Letter.__proto__`. Le premier est le prototype des instances de Letter (`a`, `b`, `z`…), alors que `Letter.__proto__` est le prototype de `Letter`.