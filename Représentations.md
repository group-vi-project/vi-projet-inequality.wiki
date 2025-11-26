## Carte de la Suisse découpée en grandes régions

- valeur affichée sur chaque grande région : écart en % sur les salaires médians, encodée avec couleur (degradé de rouge si écart négatif, degradé de vert si écart positif (+ variante color-blind friendly). Saturation indique le degré : blanc = 0, couleur saturée à 100% = écart salarial maximal (positif ou négatif) dans *tout le dataset*)
  - [on prend la valeur maximale de tout le dataset, car on veut que l'échelle de saturation reste toujours la même lorsqu'on change d'année / position professionnelle... et en même temps, ça n'a pas l'air d'être utile de mettre la saturation maximale pour le 100% d'écart]
- contrôles :
  - année : scroll, valeur par défaut = 2022
  - position professionnelle : boutons radio, valeur par défaut = "Position professionnelle - total"
- interactions :
  - hover => tooltip avec nom de la région et valeur de l'écart en % (et en CHF ?)
  - clic => passage à la vue de détail d'une région (TODO à décrire)
    

## Evolution des écarts dans le temps

- valeurs affichées : écart en % sur les salaires médians
  - [je pense que c'est mieux de montrer en % au lieu des valeurs en CHF, car les valeurs en CHF contiennent également l'évolution des salaires, ce qui pourrait masquer l'évolution des inégalités dans le temps]
  - séries : 1 par position professionnelle, y.c. "Position professionnelle - total"
- graphique : x = année, y = écart en %, type de graphique : line chart, une couleur différente par série (color-blind friendly, avec styles de traits différents ?)
  - [à discuter : en principe il devrait être négatif pour indiquer que le salaire des femmes est inférieur à celui des hommes, car dans des rares cas on peut avoir des écarts positifs. Mais ça risque de faire bizarre avec un line chart. Pour un bar chart ça serait plus habituel]
- contrôles :
  - masquer / afficher une série (en cliquant sur le nom de la série dans la légende)
  - région : boutons radio, valeur par défaut = Suisse
- interactions : tooltip sur chaque point ? avec valeur + nom de la série
- représentation alternative : l'utilisateur choisit la position professionnelle et on affiche 1 série par région


## Comparaison des salaires

- valeurs affichées : salaires en CHF de l'année 2022. Médiane, P10, P25, P75, P90 représentés en tant que boxplot.
- graphique : plusieurs paires de boxplots, cf. graphiques Cyrill dans eda.ipynb :
	- chaque paire est composée d'un boxplot pour les 5 valeurs des salaires des hommes et d'un boxplot pour les 5 valeurs des salaires des femmes, côte à côte. Celui des hommes est en bleu (foncé) et celui des femmes en rose (clair).
	- on affiche une paire de boxplots par critère de l'axe des abscisses (Grande région ou Position professionnelle, en fonction du critère fixe)
- contrôles : sélection du critère fixe :
	- soit une Position professionnelle (par ex. "Cadre inférieur") => le graphique montre les comparaisons des salaires des Cadres inférieurs par Grande région. Valeur par défaut pour la Position professionnelle = Toutes
	- soit une Grande région (par ex. "Zürich") => le graphique montre les comparaisons des salaires de Zürich par position professionnelle. Valeur par défaut pour la Grande région = Suisse


## Divers

- renommer "Position professionnelle - total" en "Toute position professionnelle confondue"