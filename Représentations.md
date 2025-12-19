## Layout général

- Navigation d'une page à l'autre avec les boutons sur la gauche, on met en évidence l'icône de la page sur laquelle on se trouve.
- Structure des pages similaire d'une page à l'autre (position des sélecteurs / filtres)
- Pour les vues Evolution et Comparaison :
	- "Reconfigure" selon Stasko : boutons de sélection des données à afficher (données d'une région ou d'une position prof)
	- ...puis filtre sur la position prof ou région
- Filtre sur l'année : Slider horizontal placé en bas, comme d'habitude dans l'axe des abscisses d'un graphique
- On voit toujours où on se trouve, on sait intuitivement qu'on peut revenir en arrière en choisissant la page / le sélecteur précédemment visité -> "Reversibilité", l'utilisateur est encouragé à explorer
- Détails à la demande : tooltips
- Data/ink ratio réduit au minimum


## Carte de la Suisse découpée en grandes régions

- Affichage des inégalités par region géographique / représentation spatiale
- Encodage de la valeur (écart salarial médian en %) par couleurs :
	- Convention : blanc = neutre = 0. Jaune - orange - rouge => écart de plus en plus grave / important. Gris = pas de données.
	- Écart négatif = femmes gagnent plus que les hommes. On a évité d'utiliser le vert, car on ne voulait pas l'associer à quelque chose de "bon". Couleur plus "neutre" : violet.
	- Palette de couleurs adaptée aux daltoniens. Pour les personnes souffrant d'achromatopsie (pas de couleur), il faudrait ajouter un pattern pour les écarts négatifs et pour l'absence de données.
	- Échelle définie sur les valeurs min et max de tout le dataset -> elle reste fixe lorsqu'on change de position prof / année
- Data/ink ratio réduit au minimum. Pas d'indication des noms des villes, car on suppose que notre public cible connaît bien la géographie de la Suisse
- Pas réussi à implémenter : clic sur une région, menu contextuel pour explorer les données de la région (cf. maquettes) : 
	- Evolution de cette région
	- Comparaison avec les autres régions
	- Comparaison des positions professionnelles de cette région


## Evolution des écarts dans le temps

- Type d'affichage : line chart, un point par valeur + ligne.
	- Abscisses : année
	- Ordonnées : valeur de l'écart salarial médian en %
		- Le but ici est d'afficher l'évolution de cet écart, on évite donc d'afficher les valeurs en CHF, car les valeurs en CHF contiennent également l'évolution des salaires, ce qui pourrait masquer l'évolution des inégalités dans le temps
- Encodage :
	- Couleur et style de trait et de point : série (position prof ou région). Le style de trait et de point permet aux personnes daltoniennes ou souffrant d'achromatopsie (pas de couleur) de distinguer les séries
	- Position du point par rapport à l'année et à la valeur de l'écart
- Sélection (selon Stasko) ...ou plutôt l'inverse : dé-sélection des séries à cacher
- Détails à la demande en tooltip (valeur)


## Comparaison des salaires

- Type d'affichage :
	- Boxplots pour l'affichage des valeurs médianes, percentiles P10, P25, P75, P90
	- Les boxplots sont le "best practice" pour la visualisation de données de distribution statistique
- Encodage :
	- Couleur : sexe. Couleurs choisies pour qu'elles soient distinguables même par les daltoniens ou avec achromatopsie
	- Position sur l'axe vertical:
		- rectangle : P25 - P75
		- ligne dans le rectangle : médiane
		- moustaches : P10 et P90
- Axe horizontal :
	- Proximité des deux boxplots homme et femme => comparaison
	- Séparation entre une région et l'autre ou entre une position prof et l'autre
	- Boxplots globaux (Suisse / Toute position professionnelle) à gauche, avec ligne verticale de séparation, puis les autres.
- Détails à la demande en tooltip (valeurs)
	- Pas réussi à cacher valeurs min et max
