## Carte de la Suisse découpée en grandes régions

- valeur affichée sur chaque grande région : écart en % sur les salaires médians, encodée avec couleur (degradé de rouge si écart négatif, degradé de vert si écart positif (+ variante color-blind friendly). Saturation indique le degré : blanc = 0, couleur saturée à 100% = écart salarial maximal (positif ou négatif) dans *tout le dataset*)
  - [on prend la valeur maximale de tout le dataset, car on veut que l'échelle de saturation reste toujours la même lorsqu'on change d'année / position professionnelle... et en même temps, ça n'a pas l'air d'être utile de mettre la saturation maximale pour le 100% d'écart]
- contrôles :
  - année : scroll, valeur par défaut = 2022
  - position professionnelle : boutons radio, valeur par défaut = "Position professionnelle - total"
- interactions :
  - hover => tooltip avec nom de la région et valeur de l'écart en % (et en CHF ?)
  - clic => passage à la vue de détail d'une région (TODO à décrire)
    
## Evolution dans le temps

- valeurs affichées : écart en % sur les salaires médians
  - [je pense que c'est mieux de montrer en % au lieu des valeurs en CHF, car les valeurs en CHF contiennent également l'évolution des salaires, ce qui pourrait masquer l'évolution des inégalités dans le temps]
  - séries : 1 par position professionnelle, y.c. "Position professionnelle - total"
- graphique : x = année, y = écart en %, type de graphique : line chart, une couleur différente par série (color-blind friendly, avec styles de traits différents ?)
  - [à discuter : en principe il devrait être négatif pour indiquer que le salaire des femmes est inférieur à celui des hommes, car dans des rares cas on peut avoir des écarts positifs. Mais ça risque de faire bizarre avec un line chart. Pour un bar chart ça serait plus habituel]
- contrôles :
  - masquer / afficher une série (en cliquant sur le nom de la série dans la légende)
  - région : boutons radio, valeur par défaut = Suisse
- interactions : tooltip sur chaque point ? avec valeur + nom de la série


## Divers

- renommer "Position professionnelle - total" en "Toute position professionnelle confondue"