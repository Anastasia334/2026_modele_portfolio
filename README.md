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


# Répartition des nuitées touristiques dans les communes du canton des Grisons en 2025

## Question de recherche

Comment les communes des Grisons se répartissent-elles selon le nombre de nuitées touristiques en 2025, et dans quelle mesure cette répartition est-elle dépendante de la densité des remontées mécaniques et des arrêts de transports publics dans chaque commune ?

## Hypothèses

- **H1 :** Les communes ayant une plus grande densité de remontées mécaniques sont également celles qui enregistrent un nombre plus élevé de nuitées touristiques.
- **H2 :** La répartition des nuitées touristiques est spatialement inégale entre les communes du canton des Grisons.
- **H3 :** L'attractivité touristique de certaines communes n'est pas expliquée uniquement par la présence de remontées mécaniques ou par la desserte en transports publics. D'autres facteurs peuvent également contribuer à leur attractivité touristique.
- **H4 :** La densité des arrêts de transports publics par commune n'est pas associée de manière statistiquement significative au nombre de nuitées touristiques.

## Variables

### 3.1 Variable à expliquer

**Nom :** Nombre de nuitées touristiques

### 3.2 Variables explicatives

**Densité des remontées mécaniques**

**Densité des arrêts de transports publics**

### 3.3 Variable transformée

**Nom :** Logarithme du nombre de nuitées

## 4. Sources de données

### 4.1 Limites administratives des communes

- **Nom de la couche :** `source_tlm_hoheitsgebiet`
- **Nom du jeu de données :** `swissBOUNDARIES3D`
- **Fournisseur :** swisstopo
- **URL :** Non renseignée
- **Date de téléchargement :** 28.10.2026
- **Type de données :** Couche vectorielle polygonale
- **Système de coordonnées :** EPSG:2056
- **Rôle :** Délimitation des communes du canton des Grisons.

### 4.2 Limites administratives du canton

- **Nom de la couche :** `source_tlm_kantonsgebiet_grisons`
- **Nom du jeu de données :** `swissBOUNDARIES3D`
- **Fournisseur :** swisstopo
- **URL :** Non renseignée
- **Date de téléchargement :** 28.10.2026
- **Type de données :** Couche vectorielle polygonale
- **Système de coordonnées :** EPSG:2056
- **Rôle :** Délimitation du canton des Grisons et définition du domaine d'étude.

### 4.3 Remontées mécaniques

- **Nom de la couche :** `source_remontees`
- **Nom du jeu de données :** `transport_winter_2056`
- **Fournisseur :** swisstopo
- **URL :** Non renseignée
- **Date de téléchargement :** 29.10.2026
- **Type de données :** Couche vectorielle linéaire
- **Système de coordonnées :** EPSG:2056
- **Types retenus :** `aerial_cableway`, `cable_car`, `chairlift`, `skilift`
- **Rôle :** Localisation des remontées mécaniques et calcul de leur densité par commune.

### 4.4 Nuitées touristiques

- **Nom de la couche :** `source_nuitee`
- **Nom du jeu de données :** `dvs_awt_econ_20250203`
- **Fournisseur :** Amt für Wirtschaft und Tourismus (AWT), canton des Grisons
- **URL :** data.gr.ch
- **Date de téléchargement :** 29.10.2026
- **Type de données :** Tableau sans géométrie
- **Rôle :** Fourniture du nombre de nuitées touristiques par commune en 2025.

### 4.5 Arrêts de transports publics

- **Nom de la couche :** `source__arrets_grisons`
- **Nom du jeu de données :** `PointExploitation`
- **Fournisseur :** Office fédéral des transports (OFT)
- **URL :** data.geo.admin.ch
- **Date de téléchargement :** 30.10.2026
- **Type de données :** Couche vectorielle ponctuelle
- **Système de coordonnées :** EPSG:2056
- **Rôle :** Localisation des arrêts de transports publics et calcul de leur densité par commune.
