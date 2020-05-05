# Scrambler
## Principe
Le scrambler mélange les bits en entrée pour éviter les longues séquences de bits de même valeur.

La sortie binaire du scrambler à l'instant _t_ est :
* b[t] = b[t-23] + b[t-18] + 1

Les valeurs d'initialisation sont :
* b[0]...b[22] = [0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0 1 0] pour le header
* b[0]...b[22] = [a b c d 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1] pour le payload avec a, b, c, d les 4 premiers bits obtenus en fin de passage du header

|![](https://puu.sh/FGDPC/f2f5136f17.png)|
|:--:|
|*Scrambler for the header and payload data in LC optimized mode*|
## Simulink
|![](https://puu.sh/FGEej/b7900fa3ef.png)|
|:--:|
|*Paramètres du scrambler*|

# LDPC encoder

# Puncturing