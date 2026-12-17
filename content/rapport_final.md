# Rapport final

## 2.1 Contexte et objectifs

Le canton des Grisons, situé dans le sud-est de la Suisse, constitue une région touristique importante, notamment grâce à ses stations de montagne, à ses remontées mécaniques et à son réseau de transports publics. Les communes présentent toutefois des niveaux d'attractivité touristique différents, qui peuvent être liés à la présence et à la densité de ces infrastructures.

L'objectif de ce projet est d'analyser la répartition spatiale des nuitées touristiques dans les communes du canton des Grisons en 2025 et d'examiner leur relation avec la densité des remontées mécaniques et des arrêts de transports publics.

![Carte des nuitées](./img/Carte_nuitees.png)

*Figure 1 – Répartition spatiale des nuitées touristiques dans les communes du canton des Grisons en 2025 réalisé avec QGIS


La question de recherche est la suivante :

« Comment les communes des Grisons se répartissent-elles selon le nombre de nuitées touristiques en 2025, et dans quelle mesure cette répartition est-elle dépendante de la densité des remontées mécaniques et des arrêts de transports publics dans chaque commune ? »

L'analyse repose sur quatre hypothèses :

- H1 : Les communes ayant une plus grande densité de remontées mécaniques enregistrent également un nombre plus élevé de nuitées touristiques.
- H2 : La répartition des nuitées touristiques est spatialement inégale entre les communes du canton des Grisons.
- H3 : L'attractivité touristique de certaines communes n'est pas expliquée uniquement par la présence de remontées mécaniques ou par la desserte en transports publics. D'autres facteurs peuvent également contribuer à leur attractivité touristique.
- H4 : La densité des arrêts de transports publics par commune n'est pas associée de manière statistiquement significative au nombre de nuitées touristiques.

Le plan d'étude comprend une analyse cartographique de la répartition des nuitées, une analyse descriptive des infrastructures touristiques et de transport, ainsi qu'une régression linéaire multiple permettant d'examiner les relations entre les variables.

## 2.2 Méthodologie

La chaîne de pré-traitement commence par la sélection des communes appartenant au canton des Grisons à partir des couches de limites administratives. Les géométries communales sont conservées et leur superficie est calculée en km².

Les remontées mécaniques sont ensuite découpées selon le territoire cantonal, puis attribuées aux communes à l'aide d'une jointure spatiale. Leur nombre est agrégé par commune.

Les arrêts de transports publics sont filtrés afin de conserver uniquement les arrêts de bus et de train, puis attribués aux communes par jointure spatiale. Leur nombre est également agrégé par commune.

Les nombres d'infrastructures sont ensuite associés aux polygones communaux par jointure attributaire. Les valeurs manquantes sont remplacées par zéro et les densités des remontées mécaniques et des arrêts de transports publics sont calculées par km².

Enfin, les données relatives aux nuitées touristiques sont jointes aux données communales à l'aide du code BFS. Une transformation logarithmique du nombre de nuitées est appliquée afin de réduire l'asymétrie de sa distribution. Les communes sans valeur disponible pour les nuitées sont exclues du tableau d'analyse statistique.

![Chaine de pré-traitements](./img/Chaine_pretraitements.png)
*Figure 2 – Chaine de pré-traitements des données

## 2.3 Résultats

La régression linéaire multiple a été réalisée sur 39 communes disposant de données sur les nuitées touristiques. La variable dépendante est le logarithme du nombre de nuitées (`log_nuitees`), tandis que les variables explicatives sont la densité des remontées mécaniques et celle des arrêts de transports publics.

![Graphique des résultats du modèle](img/output.png)
*Figure 3 – Graphique des résultats du modèle

Le modèle présente un coefficient de détermination R² de 0,278 et un R² ajusté de 0,238. Il explique ainsi environ 27,8 % de la variabilité du logarithme des nuitées touristiques. Le test global du modèle est statistiquement significatif (p = 0,00286).

La densité des remontées mécaniques présente une association positive et statistiquement significative avec les nuitées touristiques (coefficient = 4,5572 ; p = 0,0158). En revanche, l'association avec la densité des arrêts de transports publics n'est pas statistiquement significative (coefficient = 0,7411 ; p = 0,4009).

Ces résultats soutiennent l'hypothèse H1 et sont compatibles avec H4. Ils montrent également que les deux variables explicatives ne suffisent pas à expliquer l'ensemble des différences de fréquentation touristique entre les communes, ce qui est cohérent avec H3.


La représentation spatiale des résidus permet d'identifier les communes pour lesquelles le modèle tend à surestimer ou à sous-estimer le nombre de nuitées touristiques. Les résidus positifs indiquent une sous-estimation des valeurs observées par le modèle, tandis que les résidus négatifs indiquent une surestimation. Les résidus proches de zéro correspondent à des prédictions plus proches des valeurs observées.

![Carte des residus](img/Carte_residus.png) 
*Figure 4 – Carte des résidus réalisé avec QGIS


La carte met en évidence une répartition géographique hétérogène des résidus entre les communes des Grisons. Les résidus positifs, représentés en bleu, indiquent que le modèle sous-estime le logarithme des nuitées touristiques observées. Ils sont notamment visibles dans plusieurs communes de l'Engadine, comme Scuol, Zernez, Davos et Arosa. À l'inverse, les résidus négatifs, représentés en rouge et en orange, indiquent une surestimation des nuitées par le modèle. Ils apparaissent notamment dans des communes comme Lumnezia, Medel (Lucmagn), Obersaxen Mundaun et Avers.

Les communes présentant des résidus proches de zéro, représentées en vert, montrent une meilleure correspondance entre les valeurs observées et prédites. La carte révèle ainsi que le modèle ne présente pas la même précision dans toutes les régions du canton. Certaines communes enregistrent des écarts relativement importants, ce qui suggère que la densité des remontées mécaniques et celle des arrêts de transports publics ne suffisent pas à rendre compte de toute la variabilité spatiale des nuitées touristiques. D'autres facteurs locaux, non intégrés dans le modèle, peuvent également contribuer à expliquer ces différences.

## 2.4 Données et métadonnées

Le projet est organisé dans un dossier regroupant les données géographiques sources, les couches issues des traitements, les résultats de l'analyse et les fichiers nécessaires à la reproduction de l'étude.

Le dossier contient notamment `data.gpkg`, qui regroupe les couches géographiques et les données sources, ainsi que `data_analyse.gpkg`, qui contient les couches produites au cours des différentes étapes de pré-traitement et d'analyse. Ces couches comprennent notamment le domaine d'étude, les infrastructures de transport préparées, le tableau d'analyse des communes et les résultats du modèle de régression, dont la couche des résidus.

Les résultats statistiques sont également exportés sous forme de fichiers CSV, notamment `tableau_analyse.csv`, `tableau_residus.csv` et `tableau_intervalles_prediction.csv`. Le projet comprend aussi le notebook maître, qui rassemble les étapes de préparation des données, d'analyse exploratoire, de modélisation statistique et de production des résultats, ainsi qu'un fichier `README.md` présentant la question de recherche, les hypothèses, les sources de données et les instructions d'exécution.

La reproduction de l'analyse est possible en suivant les instructions du README et en exécutant les cellules du notebook dans l'ordre, depuis le dossier du projet. L'utilisation de chemins relatifs facilite son déplacement et sa réutilisation dans un autre environnement.

Cette organisation s'inscrit dans les principes FAIR, en favorisant la recherche, l'accessibilité, l'interopérabilité et la réutilisation des données et des traitements. Elle repose notamment sur l'utilisation de formats ouverts comme le GeoPackage et le CSV, la documentation des sources de données et la mise à disposition d'une procédure d'exécution reproductible.
