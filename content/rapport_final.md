# Rapport final : susceptibilité aux laves torrentielles en Valais central

Tidiane Luyet — Géoinformatique II, UNIL, 2026.

## 2.1 Contexte et objectifs

**Contexte.** Le Valais est fortement exposé aux dangers hydrologiques et cela encore plus avec un climat qui devient de plus en plus inprédictible dû au réchauffement climatique. Les laves torrentielles, écoulements rapides de boue et de blocs qui prennent naissance dans les torrents de montagne, y sont très destructrices. Le Canton cartographie ces dangers , notamment le services des dangers naturels. Ce projet cherche à tester si un modèle simple, basé sur trois facteurs physiques, peut reproduire des cartes similaires sans avoir de donnée à priori. 

**Question de recherche.** Dans les districts de Sierre, Hérens, Sion et Loèche, dans quelle mesure un modèle de classification basé sur la pente, la géologie de surface et la distance aux torrents prédit-il les zones de danger cartographiées par le Canton, et quelle part des zones urbaines valaisanne y est exposée ?

**Objectifs.**
1. Construire une chaîne de traitement reproductible, de la donnée brute (téléchargeable en sur internet) à un tableau d'analyse raster avec une résolution de 10 mètres.
2. Comparer deux modèles de classification (régression logistique, forêt aléatoire).
3. Cartographier les prédictions et quantifier leur incertitude.
4. Estimer la part de la zone urbaine exposée.

**Plan d'étude.** (1) Géodonnées et pré-traitements QGIS ; (2) exploration (cartes, distributions, corrélations) ; (3) modélisation et choix du modèle ; (4) résidus et incertitudes ; (5) carte de susceptibilité et zone urbaine exposée.

## **Hypothèses ajustées après l'exploration des données**

| | Hypothèse de départ | Ce que montrent les distributions et corrélations | Hypothèse ajustée |
|---|---|---|---|
| **H1** | La pente, la géologie et la distance aux torrents expliquent significativement la répartition des zones de danger. | Pente : médiane de 9° dans les zones de danger contre 25° ailleurs (corrélation −0,46). Géologie : 90 % de cellules à risque sur les « autres dépôts » contre 45 % sur les matériaux instables (corrélation −0,28). Distance aux torrents : médiane de 120 m dans les deux classes (corrélation +0,07). Torrent actif : écart faible (+0,06). | Ces facteurs expliquent **en partie** la répartition des zones de danger. Seule la pente se détache. « Significativement » est retiré : on mesurera ce que le modèle retrouve sur des zones non vues. |
| **H2** | Un modèle entraîné sur un bassin versant précis garde une capacité prédictive satisfaisante à l'échelle régionale. | Les données ne comportent pas de découpage en bassins versants. | Un modèle entraîné sur une partie du territoire garde une capacité prédictive satisfaisante sur des **blocs spatiaux de 5 km non vus**. L'hypothèse de départ n'est pas testable. |
| **H3** | Une part non négligeable des zones urbaines se situe dans des zones de haute susceptibilité. | Les zones de danger sont plus plates que le reste, et les zones urbaines occupent probablement surtout des terrains plats. | Une part non négligeable des zones urbaines se situe dans des zones prédites à risque, **en tenant compte de la pente** : une partie de l'exposition viendra de la planéité seule. |

**Limite des données** : la couche DANAT regroupe les dangers des cours d'eau latéraux (crue, lave torrentielle, érosion de berge) sans distinguer le processus. La variable à expliquer est donc un indicateur du danger de lave torrentielle, pas une carte de laves.

## 2.2 Méthodologie

### Géodonnées

Toutes les données sont téléchargées le 27.10.2026 et en CH1903+ / LV95 (EPSG:2056). Les liens sont publics.

| Données | Nom de la couche | Fournisseur | Type | Lien de téléchargement | Date de téléchargement | Système de coordonnées | Résolution / échelle | Rôle dans l'analyse |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Réseaux hydrographiques (`source_courants`) | swissTLM3D — cours d'eau | swisstopo | vecteur (lignes) | https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d | 27.10.2026 | CH1903+ / LV95 (EPSG:2056) | échelle nationale | variable d'entrée |
| Bâtiments (`source_batiments`) | swissTLM3D — bâtiments | swisstopo | vecteur (polygones) | https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d | 27.10.2026 | CH1903+ / LV95 (EPSG:2056) | échelle nationale | variable d'entrée |
| Limites administratives (`source_zone_etude`) | swissBOUNDARIES3D — districts | swisstopo | vecteur (polygones) | https://www.swisstopo.admin.ch/fr/modele-du-territoire-swissboundaries3d | 27.10.2026 | CH1903+ / LV95 (EPSG:2056) | échelle nationale | découpage de la zone d'étude |
| Couverture géologique (`source_geologie`) | swissGEOCOVER2D — dépôts non consolidés (`Unconsolidated_Deposits_PLG`) | swisstopo | vecteur (polygones) | https://www.swisstopo.admin.ch/fr/modele-geologique-2d-geocover | 27.10.2026 | CH1903+ / LV95 (EPSG:2056) | échelle nationale | variable d'entrée |
| Altitude (`source_alti`) | swissALTI3D — MNT régional | swisstopo | raster (grille 10 m) | https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissaltiregio | 27.10.2026 | CH1903+ / LV95 (EPSG:2056) | 10 m | variable d'entrée |
| Classification des dangers des cours d'eau latéraux (`source_dangers`) | DANAT Hydrologie | CC GEO // État du Valais (SIT Valais) | vecteur (polygones) | https://open-data-sitvalais.hub.arcgis.com/datasets/sitvalais::danat-hydrologie/explore | 27.10.2026 | epsg:3857 - wgs 84  | - | variable à expliquer |d

**Incertitude de mesure des données d'origine.**
- **Altitude.** swisstopo donne pour swissALTI3D (modèle voisin, plus fin) une précision altimétrique de 0,3 m (1σ) avec les données LiDAR récentes, de 0,5 m (1σ) avec les anciennes, et de 1 à 3 m (1σ) au-dessus de 2 000 m en stéréocorrélation ([release 2020](https://www.swisstopo.admin.ch/dam/fr/sd-web/JlkHJwNfqWi7/swissalti3d-release2020-FR.pdf), [release 2022](https://www.swisstopo.admin.ch/dam/de/sd-web/0bxG5eAbQFJb/swissalti3d-release2022-DE.pdf)). **Je n'ai pas trouvé de valeur publiée pour swissALTIRegio** : on retient ces valeurs comme ordre de grandeur.
- **Cours d'eau et bâtiments (swissTLM3D).** Précision meilleure que 1 m en x, y et z pour la plupart des objets, de l'ordre de 0,5 m pour les toits ([EuroGeographics 2019](https://eurogeographics.org/app/uploads/2020/05/EuroGeographics_AnnualReview2019_Switzerland.pdf)).
- **Géologie.** Cartes sources à l'échelle 1:25 000 (1 mm sur la carte = 25 m au sol). Aucune précision numérique n'est publiée : le tracé des limites est incertain de l'ordre de quelques mètres à quelques dizaines de mètres (estimation).
- **Danger (DANAT).** Le degré de danger combine la probabilité du processus (temps de retour de 30, 100, 300 ans et extrême) et son intensité (trois niveaux) ([SDANA](https://www.vs.ch/web/sdana/crues-et-laves-torrentielles)). Aucune incertitude chiffrée n'est publiée : ce sont des zones modélisées, pas des mesures.

### Chaîne de pré-traitement

Schéma en [annexe](#annexe). Chaque étape correspond à une couche du GeoPackage (préfixes `source_`, `temp_`, `input_`, `results_`).

**QGIS (modeleur graphique).**
1. *Zone d'étude* : sélection par expression des districts Sierre, Hérens, Sion et Loèche, puis dissolution.

2. *Pente* : découpage du MNT, calcul de la pente en degrés (`input_pente`).

3. *Torrents* : découpage du réseau, échantillonnage de la pente le long de chaque tronçon, jointure de la pente moyenne, puis sélection des torrents actifs (pente moyenne d'environ 11°, soit 20 %). Calcul de la distance aux torrents (`input_distance_torrents`) et rasterisation des torrents (`input_torrents_raster`, 1 = torrent).

4. *Géologie* : découpage de la couche, création des colonnes « meuble » et « stable », rasterisation binaire (`input_geologie_raster`, 1 = matériaux instables)

5. *Danger* : découpage et reprojection (EPSG:2056), rasterisation du champ `DEGRE_DANG` à 10 m(taille des cellules raster), NoData = 0 (`input_dangers_raster`). Toute cellule de degré ≥ 1 est « présence ».

6. *Zone urbaine* : bâtiments découpés, tampon, dissolution en un polygone. [75m: rayon du tampon.]

**Python (notebook).**
7. Recalage des rasters sur la grille de la pente (plus proche voisin, 5449 × 4330 cellules).

8. Masque des cellules utilisables : quatre variables renseignées, dans la zone d'étude, à moins de 500 m d'un torrent. Sans ce filtre, le modèle étendait le risque à toute la plaine du Rhône, car il associe le terrain plat au danger.

9. Échantillon équilibré de 10 000 cellules par classe, séparé par blocs de 5 km (70 % entraînement, 30 % test, graine `SEED = 42`).

## 2.3 Résultats

### Données

Le domaine compte 6 948 027 cellules, dont 436 928 en zone de danger (6,3 %). La pente est la variable la plus liée au danger (corrélation −0,46) : la pente médiane est d'environ 9° dans les zones de danger et de 25° ailleurs. Les zones de danger se situent donc surtout là où les laves s'écoulent et se déposent, non là où elles s'initient.

```{figure} img/carte_inventaire_danat.png
:name: fig-danat
:width: 90%

Inventaire DANAT des zones de danger dans la zone d'étude.
```

### Régression spatialisée

Deux modèles sont comparés sur 20 blocs de test (5 718 cellules, dont 3 029 à risque ; un modèle qui répondrait toujours « risque » aurait une exactitude de 0,53).

```{figure} img/carte_blocs_test.png
:name: fig-blocs
:width: 90%

Séparation par blocs de 5 km : blocs d'entraînement (gris) et de test (rouge).
```

| Modèle | Exactitude (test) | Précision | Sensibilité | F1 | Exactitude (entraînement) |
|---|---|---|---|---|---|
| **Régression logistique** (retenue) | 0,696 | 0,742 | 0,654 | 0,695 | 0,744 |
| Forêt aléatoire | 0,711 | 0,770 | 0,649 | 0,704 | 0,823 |

L'écart d'exactitude entre les deux modèles est de +0,015, avec un intervalle de confiance à 95 % de −0,002 à +0,039 (bootstrap par blocs, 1 000 tirages) : il contient zéro. On retient donc la **régression logistique**, plus simple et interprétable, alors que la forêt surapprend davantage.

| Variable | Coefficient (régression logistique, variables standardisées) | Importance (forêt aléatoire) |
|---|---|---|
| Pente | −1,15 | 0,72 |
| Géologie | −0,35 | 0,05 |
| Distance aux torrents | −0,21 | 0,22 |
| Torrent actif | +0,16 | 0,01 |

```{figure} img/carte_susceptibilite.png
:name: fig-susceptibilite
:width: 90%

Susceptibilité aux laves torrentielles (régression logistique, cellules de 10 m). Valeurs relatives, pas des probabilités réelles.
```

Les valeurs les plus élevées forment des bandes au pied des versants, en bordure de la plaine du Rhône, et des couloirs le long des torrents (@fig-susceptibilite).

### Incertitudes

| Type | Source | Valeur |
|---|---|---|
| **Mesure** | Altitude (référence swissALTI3D, pas de valeur publiée pour swissALTIRegio) | ±0,3 à 0,5 m (1σ) ; ±1 à 3 m (1σ) au-dessus de 2 000 m |
| | Pente dérivée, sur terrain plat | ±0,7° (si l'altitude est précise à 0,3 m) à ±7,4° (à 3 m) : borne haute |
| | Cours d'eau et bâtiments (swissTLM3D) | moins de 1 m, environ 0,5 m pour les toits |
| | Limites géologiques (carte au 1:25 000) | de quelques mètres à quelques dizaines de mètres (estimation) |
| | Rasterisation à 10 m | ±5 m en position (7,1 m au plus en diagonale) |
| | Zones de danger DANAT | zones modélisées, pas d'incertitude chiffrée publiée |
| **Estimation** | Exactitude de la régression logistique (bootstrap par blocs) | 0,696, intervalle à 95 % de X à Y |
| | Écart d'exactitude forêt − régression logistique | +0,015, intervalle à 95 % de −0,002 à +0,039 (contient zéro) |
| | Classe de chaque cellule (prédiction conforme, couverture visée de 90 %) | 53,1 % des cellules « incertaines » (3 688 655 cellules, seuil q̂ = 0,74) |
| **Visualisation** | Probabilités de la carte | relatives : l'échantillon d'entraînement compte 50 % de cellules à risque, contre 6,3 % en réalité |
| | Carte binaire (seuil de 0,5) | 27,9 % des cellules classées « risque », soit environ 4 fois le taux réel |
| | Résidus moyens (test) | +0,40 pour les cellules à risque, −0,36 pour les autres : modèle peu tranché |

La prédiction conforme est choisie parce que le modèle donne une classe par cellule et non une valeur : on veut savoir, cellule par cellule, où il peut se tromper, ce que ne dit pas un intervalle de confiance sur une métrique.

**Écart aux attentes.** Les résultats s'écartent de l'attendu : la pente a un effet négatif et la géologie instable est associée à moins de danger. Les zones DANAT décrivent surtout des zones d'écoulement et de dépôt, regroupent plusieurs processus, et tiennent probablement compte d'ouvrages de protection que le modèle ne voit pas ; de plus, une « absence » est une cellule hors des zones cartographiées, pas forcément sûre.

```{figure} img/carte_prediction_conforme.png
:name: fig-conforme
:width: 90%

Prédiction conforme : absence, risque, incertain (couverture visée de 90 %).
```

**Visualisation.** L'échantillon d'entraînement est équilibré (50 % de cellules à risque) alors que le taux réel est de 6,3 % : avec le seuil de 0,5, 27,9 % des cellules sont classées « risque ». Les probabilités se lisent donc comme un classement, pas comme un risque réel. La carte est représentée à 10 m ; les résidus moyens sont de +0,40 (cellules à risque) et −0,36 (cellules sans risque), et les erreurs se concentrent dans certains blocs.

### Zone urbaine exposée

La zone urbaine couvre 2 090 688 cellules (environ 209 km²). Sur les 1 514 921 cellules prédites, **14 % sont classées « risque »** (212 843), 68 % « incertain » et 18 % « absence » ; 575 767 cellules sont hors du domaine prédit. Pour comparaison, 7,8 % du domaine est classé « risque ».

```{figure} img/carte_zone_urbaine.png
:name: fig-urbaine
:width: 90%

Zone urbaine à risque (rouge) et incertaine (rose) selon la prédiction conforme.
```

### Analyse au regard des hypothèses

- **H1 : confirmée en partie.** Le modèle fait nettement mieux que le hasard (exactitude de 0,70 contre 0,53), mais manque environ un risque réel sur trois et laisse 53 % du domaine incertain. La pente domine avec un effet négatif, contraire à l'attente initiale, la géologie pèse peu.
- **H2 : non testée directement.** Les blocs de 5 km limitent la fuite d'information entre voisins sans la supprimer.
- **H3 : confirmée, avec réserve.** La zone urbaine est plus exposée que l'ensemble du domaine, mais une part de cette exposition vient du fait qu'elle est plate, et que le modèle associe le terrain plat au risque.

**Limites.**
- Les cartes DANAT regroupent les dangers hydrologiques des cours d'eau latéraux (crues, débordements de laves torrentielles, érosion des berges) : la couche téléchargée n'indique pas le processus. La cible est donc un proxy du danger de lave torrentielle.
- Une « absence » est une cellule hors des zones cartographiées, pas forcément sûre, et ces zones tiennent probablement compte d'ouvrages de protection que le modèle ne voit pas.
- Quatre variables ne décrivent ni le bassin versant, ni les précipitations, ni la courbure. Environ 183 000 cellules à risque, trop éloignées des torrents, sont exclues du domaine.

## 2.4 Données et métadonnées

Le projet complet est empaqueté dans une archive de moins de 2 Go : [télécharger Luyet_Tidiane_Projet.zip](https://unils-my.sharepoint.com/:u:/r/personal/tidiane_luyet_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Ftidiane%5Fluyet%5Funil%5Fch%2FDocuments%2FG%C3%A9oinformatique%20II%2FLuyet%5FTidiane%5FProjet%2Ezip&parent=%2Fpersonal%2Ftidiane%5Fluyet%5Funil%5Fch%2FDocuments%2FG%C3%A9oinformatique%20II&share=cQr0W%2DCNM1BqQqPd8lljhFvXEgUD8yMxUrsFWiiopPSV9l9K6w). Le code et le rapport sont publiés sur le site GitHub Pages du projet : [https://tidianeluyet.github.io/portfolio/](https://tidianeluyet.github.io/portfolio/).

| Élément | Contenu |
|---|---|
| `Luyet_Tidiane_Projet.gpkg` | couches vectorielles du projet, nommées `source_`, `temp_`, `input_` et `results_` (données sources déjà découpées à la zone d'étude) |
| `Luyet_Tidiane_Projet.qgz` | projet QGIS avec les couches et leur symbologie |
| `Luyet_Tidiane_Projet.model3` | modèle graphique de la chaîne de pré-traitements |
| `Luyet_Tidiane_Projet.ipynb` | notebook maître, exécuté, graine fixée (42) |
| `requirements.txt`, `README.md` | versions des librairies Python et mode d'emploi |
| rasters (GeoTIFF) | `input_` : pente, distance aux torrents, géologie, torrents, danger ; `results_` : susceptibilité, carte binaire, prédiction conforme, zone urbaine exposée |

Les données sources sont issues de portails de données ouvertes (swisstopo, SIT Valais) et référencées par leur lien et leur date de téléchargement (27.10.2026). Les formats sont ouverts (GeoPackage, GeoTIFF, notebook Jupyter), le système de coordonnées (EPSG:2056) et la résolution (10 m) sont les mêmes pour toutes les couches, et les incertitudes sont documentées (section 2.3). La chaîne est automatisée (modèle QGIS et notebook) et les versions

## Annexe

Chaîne de pré-traitement (QGIS) : ovales bleus = données sources, rectangles jaunes = géotraitements, ovales verts = données transformées.

```{figure} img/chaine_pretraitement.png
:name: annexe
:width: 100%

Schéma de la chaîne de pré-traitement.
```
