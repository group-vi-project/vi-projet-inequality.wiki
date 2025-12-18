
***
The data set contains missing values. The distribution of the missing values over the dataset is visualized in the following heat map plot, where yellow means the value is missing:

<img width="831" height="600" alt="image" src="https://github.com/user-attachments/assets/e5f9b6bf-0828-41b7-bcaa-79e66ca8370f" />

The numeric columns of the dataset contain 47 missing values each. 
We then looked for the catégories that contain the most missing data:  
**In "years":**  
2012     6  
2014     6  
2016     7  
2018    12  
2020     8  
2022     8   

**In "regions":**  
Ticino              23  
Ostschweiz           9  
Zentralschweiz       8  
Nordwestschweiz      6  
Région lémanique     1  

**In "position":**  
Responsable de l'exécution des travaux    19  
Cadre inférieur                           15  
Cadre supérieur et moyen                  13  

**In "Sexe":**  
Femmes          39  
Hommes           7  
Sexe - total     1  


The most missing values can be found in the data from year 2018 (2x more than the other years) and in the region of Ticino (betwenn 2x to 23x more than the other regions). The positions do not show big outliers when counting the missing values. This leads to the conclusion, that the missing values is really linked to the organization of the surveys , and that this was constraint by certain circumstances in 2018, as well as in generally in the region Ticino. Reasons could be the lack of personal or financial ressources to execute the surveys.

