# Tone mapping
Cette fonctionnalité n'est pas traitée pour le moment.

# Constellation encoder
## Principe
Le constellation encoder associe un groupe de `M` bits (eg. `1001`) à des coordonnées `(I,Q)` (eg. `(3,-1)`) qui seront traités numériquement par la suite comme un nombre complexe `I+jQ`.

La taille `M` de la constellation conditionne le débit maximal atteignable qui sera `B*M bit/s` avec `B` la bande passante de la modulation.

## Simulink
|![](https://puu.sh/FGGPD/eb0bd13c47.png)|
|:--:|
|*Paramètres du bloc QPSK (M=2)*|