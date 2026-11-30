# Rapport final

## 2.1 Contexte et objectifs

Le canton des Grisons, situé dans le sud-est de la Suisse, constitue une région touristique importante, notamment grâce à ses stations de montagne, à ses remontées mécaniques et à son réseau de transports publics. Les communes présentent toutefois des niveaux d'attractivité touristique différents, qui peuvent être liés à la présence et à la densité de ces infrastructures.

L'objectif de ce projet est d'analyser la répartition spatiale des nuitées touristiques dans les communes du canton des Grisons en 2025 et d'examiner leur relation avec la densité des remontées mécaniques et des arrêts de transports publics.

<img width="2138" height="1505" alt="image" src="https://github.com/user-attachments/assets/324b3a4a-5548-41c6-a551-052c04147ea2" />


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

<img width="1398" height="995" alt="image" src="https://github.com/user-attachments/assets/39f64906-889d-41bd-a8ed-54eb6e61c24a" />

## 2.3 Résultats

La régression linéaire multiple a été réalisée sur 39 communes disposant de données sur les nuitées touristiques. La variable dépendante est le logarithme du nombre de nuitées (`log_nuitees`), tandis que les variables explicatives sont la densité des remontées mécaniques et celle des arrêts de transports publics.

<img width="1590" height="593" alt="image" src="https://github.com/user-attachments/assets/f78a8bbe-5931-4341-9ff6-d093af299347" />


Le modèle présente un coefficient de détermination R² de 0,278 et un R² ajusté de 0,238. Il explique ainsi environ 27,8 % de la variabilité du logarithme des nuitées touristiques. Le test global du modèle est statistiquement significatif (p = 0,00286).

La densité des remontées mécaniques présente une association positive et statistiquement significative avec les nuitées touristiques (coefficient = 4,5572 ; p = 0,0158). En revanche, l'association avec la densité des arrêts de transports publics n'est pas statistiquement significative (coefficient = 0,7411 ; p = 0,4009).

Ces résultats soutiennent l'hypothèse H1 et sont compatibles avec H4. Ils montrent également que les deux variables explicatives ne suffisent pas à expliquer l'ensemble des différences de fréquentation touristique entre les communes, ce qui est cohérent avec H3.

## 2.4 Données et métadonnées

L'ensemble du projet est organisé dans un GeoPackage (`data_analyse.gpkg`), qui regroupe les couches sources, les couches intermédiaires et les résultats de l'analyse.

Les tableaux statistiques sont également exportés au format CSV, notamment le tableau d'analyse, les résidus et les intervalles de prédiction.

