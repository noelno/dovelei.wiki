Une expression régulière est encadrée par des barres obliques, à la différence des chaînes de caractère qui sont entre guillemets.

`/abc/` contient exactement la suite de caractères "abc"  
Ex : **abc** d**abc**d d**abc**  
Note : fonctionne aussi avec les nombres. `/123/` fait matcher 4**123**, **123**4…  

`/\d\d\d\d/` contient quatre chiffres à la suite.  
`\d` est le caractère de remplacement des chiffres ("d" pour digit)  
Ex : vato**1234**east **1664** 11/07/**2012**  
`\D` est le caractère de remplacement des non-chiffres.

`/..../` contient quatre caractères à la suite, n'importe lesquels, même un espace.  
Contrairement au caractère `d` qui une fois échappé avec une barre oblique inversée devient un métacaractère, `.` est d'office un métacaractère et devient un point normal une fois échappé avec une barre oblique.  
`/...\./` a une correspondance avec **abc.**de, I** am.**, i1**1ad.**…  

`/[cmpt]/` contient l'un des caractères suivants : c, m, p et t, suivi de la suite de lettres "arie".  
`/[cmpt]arie/` a une correspondance avec **carie**, **marie**, **parie**, o**tarie**.  

`/[^c]arie/`  ne correspond pas si le a est précédé d'un c, par exemple carie. Par contre **marie**, **parie**, o**tarie** correspondent.

`/[0-6][a-z]/` contient la suite de caractères suivantes :  
* un premier caractère qui est forcément soit 0, soit 1… jusqu'à 6 (n'importe quel chiffre de 0 à 6)  
* un deuxième caractère qui est une lettre minuscule (n'importe quelle lettre de a à z)  
