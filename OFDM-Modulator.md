# IDFT
## Principe
L'IDFT transforme un signal temporel complexe représentant les N sous-porteuses en un signal temporel complexe représentant les données modulées sous forme temporelle.

|![](https://puu.sh/FNN9J/bb809f5244.png)|
|:--:|
|*Principe de fonctionnement du bloc IFFT*|

# Cyclic prefix

# Frequency up-shift
## Principe
Le signal en sortie de l'IDFT est complexe donc il ne peut pas être transmis physiquement sous cette forme.
Pour le rendre réel, il subit d'abord un décalage en fréquence `F_US = BW/2 + delta` de manière amener le spectre vers les fréquences positives. Puis uniquement la partie réelle du signal résultant est conservée.

Le schéma suivant démontre que cette opération se fait sans perte d'information.
|![](https://puu.sh/FNQ1k/019b12921d.png)|
|:--:|
|*Principe de fonctionnement du bloc up-shift*|

Le détail des opérations dans le domaine temporel se présente comme suit : 
|![](https://puu.sh/FQCno/77f72dae50.png)|
|:--:|
|*Développement mathématique des opérations précédentes*|

