# Scrambler
## Principe
Le scrambler mélange les bits en entrée pour éviter les longues séquences de bits de même valeur.

La sortie binaire du scrambler à l'instant _t_ est :
* `out[t] = in[t] + out[t-18] + out[t-23]`

Les valeurs d'initialisation sont :
* `out[0]...out[22] = [0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0]` pour le header
* `out[0]...out[22] = [a b c d 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1]` pour le payload avec a, b, c, d les 4 premiers bits obtenus en fin de passage du header

|![](https://puu.sh/FGDPC/f2f5136f17.png)|
|:--:|
|*Scrambler for the header and payload data in LC optimized mode*|
## Simulink
Le vecteur d'initialisation est `[1 1 1 1 ... 1]` car toutes les données transmises seront considérées comme faisant partie du payload par souci de simplicité.
|![](https://puu.sh/FGFz2/289884fc9f.png)|
|:--:|
|*Paramètres du scrambler*|

# LDPC encoder
## Principe
L'encodage LDPC (Low Density Parity Check) concatène des bits de parité au message utile, ce qui permet à la réception de détecter les bits erronés et de les corriger.

La sortie `B` de l'encodeur LDPC peut s'exprimer simplement comme le produit d'un vecteur d'entrée `A` par une matrice de parity-check `H` : 

`B = H*A`

La matrice `H` à utiliser dépend du code rate choisi (`1/2, 2/3, 5/6, 16/18, 20/21`) et de la taille des blocs d'informations à transmettre (`168, 960, 4320`). La matrice `H` est donnée sous sa forme compacte dans la norme LiFi, par exemple : 
|![](https://puu.sh/FGG9t/c67c000e61.png)|
|:--:|
|*Exemple de matrice de parity-check sous forme compacte*|

## Simulink
|![](https://puu.sh/FGFz2/289884fc9f.png)|
|:--:|
|*Paramètres de l'encodeur LDPC*|

# Puncturing
## Principe
Le puncturing consiste à supprimer certains bit de parité si nécessaire et donc augmenter le code rate sans avoir à modifier le décodeur. Il offre donc un paramètre de réglage supplémentaire du code rate, plus flexible.

## Simulink
|![](https://puu.sh/FNAyi/d75df959a6.png)|
|:--:|
|*Paramètres du bloc de puncturing*|
