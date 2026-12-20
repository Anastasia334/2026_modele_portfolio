# README

Projet personnel de : Anastasia Fornara - UNIL, Géoninformatique II - semestre automne 2026

## Structure du répertoire
```
├── content
│   ├── apropos.md
│   ├── portfolio.md
│   ├── notebook_maitre.ipynb
│   ├── rapport_final.md
│   └── img
│      ├── Carte_nuitees.png
│      ├── Carte_residus.png
│      ├── Chaine_pretraitements.png
│      ├── image.png
│      ├── ma_photo.png
│      ├── matrice.png
│      └── output.png
```


### Répartition des nuitées touristiques dans les communes du canton des Grisons en 2025

### Question de recherche

Comment les communes des Grisons se répartissent-elles selon le nombre de nuitées touristiques en 2025, et dans quelle mesure cette répartition est-elle dépendante de la densité des remontées mécaniques et des arrêts de transports publics dans chaque commune ?

### Hypothèses

- **H1 :** Les communes ayant une plus grande densité de remontées mécaniques sont également celles qui enregistrent un nombre plus élevé de nuitées touristiques.
- **H2 :** La répartition des nuitées touristiques est spatialement inégale entre les communes du canton des Grisons.
- **H3 :** L'attractivité touristique de certaines communes n'est pas expliquée uniquement par la présence de remontées mécaniques ou par la desserte en transports publics. D'autres facteurs peuvent également contribuer à leur attractivité touristique.
- **H4 :** La densité des arrêts de transports publics par commune n'est pas associée de manière statistiquement significative au nombre de nuitées touristiques.

### Variables

Variable à expliquer : Nombre de nuitées touristiques

Variables explicatives : Densité des remontées mécaniques et Densité des arrêts de transports publics

Variable transformée : Logarithme du nombre de nuitées

### Sources de données

#### Limites administratives des communes

- **Nom de la couche :** `source_tlm_hoheitsgebiet`
- **Nom du jeu de données :** `swissBOUNDARIES3D`
- **Fournisseur :** swisstopo
- **URL :** https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d 
- **Date de téléchargement :** 28.10.2026
- **Type de données :** Couche vectorielle polygonale
- **Système de coordonnées :** EPSG:2056
- **Rôle :** Délimitation des communes du canton des Grisons.

#### Limites administratives du canton

- **Nom de la couche :** `source_tlm_kantonsgebiet_grisons`
- **Nom du jeu de données :** `swissBOUNDARIES3D`
- **Fournisseur :** swisstopo
- **URL :** https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d 
- **Date de téléchargement :** 28.10.2026
- **Type de données :** Couche vectorielle polygonale
- **Système de coordonnées :** EPSG:2056
- **Rôle :** Délimitation du canton des Grisons et définition du domaine d'étude.

#### Remontées mécaniques

- **Nom de la couche :** `source_remontees`
- **Nom du jeu de données :** `transport_winter_2056`
- **Fournisseur :** swisstopo
- **URL :** https://data.geo.admin.ch/browser/index.html#/collections/ch.swisstopo.bahnen-winter/items/bahnen-winter 
- **Date de téléchargement :** 29.10.2026
- **Type de données :** Couche vectorielle linéaire
- **Système de coordonnées :** EPSG:2056
- **Types retenus :** `aerial_cableway`, `cable_car`, `chairlift`, `skilift`
- **Rôle :** Localisation des remontées mécaniques et calcul de leur densité par commune.

#### Nuitées touristiques

- **Nom de la couche :** `source_nuitee`
- **Nom du jeu de données :** `dvs_awt_econ_20250203`
- **Fournisseur :** Amt für Wirtschaft und Tourismus (AWT), canton des Grisons
- **URL :** https://www.gr.ch/IT/istituzioni/amministrazione/dvs/awt/statistik/Tourismus/Seiten/Beherbergungsstatistik.aspx 
- **Date de téléchargement :** 29.10.2026
- **Type de données :** Tableau sans géométrie
- **Rôle :** Fourniture du nombre de nuitées touristiques par commune en 2025.

#### Arrêts de transports publics

- **Nom de la couche :** `source_arrets_grisons`
- **Nom du jeu de données :** `PointExploitation`
- **Fournisseur :** Office fédéral des transports (OFT)
- **URL :** https://data.geo.admin.ch/browser/#/collections/ch.bav.haltestellen-oev/items/haltestellen-oev
- **Date de téléchargement :** 30.10.2026
- **Type de données :** Couche vectorielle ponctuelle
- **Système de coordonnées :** EPSG:2056
- **Rôle :** Localisation des arrêts de transports publics et calcul de leur densité par commune.

### Instructions d'exécution

1. **Environnement Python**

   Le notebook a été développé avec Python. Les bibliothèques nécessaires à son exécution sont `geopandas`, `pyogrio`, `pandas`, `numpy`, `matplotlib`, `statsmodels`, `scipy` et `scikit-learn`.

   Les bibliothèques peuvent être installées à l'aide de la première cellule du notebook, qui contient la commande `%pip install`. Python 3.11 est recommandé.

2. **Organisation des fichiers**

   Avant l'exécution, placer le notebook `notebook_maitre.ipynb` et le fichier `data.gpkg` dans le même dossier de projet.

   Le notebook utilise des chemins relatifs (`Path(".")`) pour accéder aux fichiers. Il n'est donc pas nécessaire de modifier les chemins d'accès si la structure du dossier est conservée.

3. **Exécution du notebook**

   Ouvrir `notebook_maitre.ipynb` dans Jupyter Notebook ou JupyterLab. Exécuter les cellules dans l'ordre, de haut en bas, en commençant par la cellule d'installation des bibliothèques et en poursuivant jusqu'à la dernière cellule.

   Pour une exécution complète, utiliser la commande *Kernel > Restart Kernel and Run All Cells*. Cette opération permet de réinitialiser l'environnement Python et de réexécuter l'ensemble des étapes de l'analyse.

   La graine aléatoire est fixée à `42` (`RANDOM_STATE = 42`) afin de garantir la reproductibilité de la séparation entre les données d'entraînement et de test.

4. **Fichiers générés**

   L'exécution du notebook produit le GeoPackage `data_analyse.gpkg`, qui contient les couches intermédiaires, le tableau d'analyse et les résultats géographiques de la modélisation.

   Les tableaux de résultats sont également exportés au format CSV :
   - `tableau_analyse.csv` : données utilisées pour la modélisation ;
   - `tableau_residus.csv` : valeurs observées, prédites et résidus ;
   - `tableau_intervalles_prediction.csv` : prédictions et intervalles de prédiction à 95 %.

Le projet complet est empaqueté et disponible au téléchargement dans un dossier regroupant les données géographiques sources, les couches issues des traitements, les résultats de l'analyse et les fichiers nécessaires à la reproduction de l'étude disponible au lien
https://unils-my.sharepoint.com/:u:/r/personal/anastasia_fornara_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fanastasia%5Ffornara%5Funil%5Fch%2FDocuments%2FTERZO%20ANNO%2Fgeoinformatique%20II%2FFornara%5FAnastasia%5Fprojet%2Ezip&parent=%2Fpersonal%2Fanastasia%5Ffornara%5Funil%5Fch%2FDocuments%2FTERZO%20ANNO%2Fgeoinformatique%20II&share=cQqOj1H2EAReQZNKwfjCEFpfEgUDeYMh4nqbHFov7WyN2%2DnU1g 

5. **Attention lors d'une nouvelle exécution**

   Le GeoPackage de sortie peut contenir des couches issues d'exécutions précédentes. Pour effectuer une nouvelle exécution complète sans accumuler d'anciennes données ou de doublons, sauvegarder d'abord les résultats nécessaires, puis supprimer ou archiver `data_analyse.gpkg` avant de relancer le notebook. Le fichier source `data.gpkg` ne doit pas être supprimé.
