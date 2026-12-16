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
│      └── Carte_residus.png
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
