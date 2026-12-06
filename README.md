# Atelier Machine Learning — Groupe 3

## Profils météorologiques des pays avec K-Means

### Membres du groupe

- HENOVI Komla Alban
- KARMANI Chaimae
- EBBABE Lalla
- MANYI FOTSING Monica Falida
- OUQELLA Fatima

## Présentation du projet

Ce projet explore les ressemblances entre pays à partir de cinq mesures météorologiques. Nous utilisons K-Means, une méthode de classification non supervisée : les groupes ne sont pas définis à l'avance, mais construits à partir des profils présents dans les données.

Le notebook est organisé selon le plan IMRADC : Introduction, Matériel et méthodes, Résultats, Analyse, Discussion et Conclusion. Il contient les étapes de préparation des données, le choix du nombre de groupes, les visualisations et l'interprétation des résultats.

## Données et variables

Le jeu de données a été publié sur Kaggle par [Nidula Elgiriyewithana (@nelgiriyewithana)](https://www.kaggle.com/nelgiriyewithana/datasets). La page du [World Weather Repository](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository/data) décrit des relevés quotidiens des conditions météo courantes dans les capitales du monde, annonce plus de 40 variables et indique un début au 29 août 2023.

La copie analysée pour ce projet contient 170 928 lignes et 41 colonnes, datées du 16 mai 2024 au 13 octobre 2026. L'intervalle médian entre relevés d'une même localité est d'environ un jour, même si les horaires varient et que certaines dates comportent deux relevés. **Le CSV n'est pas inclus dans ce dépôt** : Kaggle indique une licence « Other (specified in description) » sans lien de licence explicite. Pour reproduire l'analyse, téléchargez-le depuis Kaggle et placez-le localement dans `data/GlobalWeatherRepository.csv`.

Les observations sont des points associés à des noms de localités et à des coordonnées, pas des cellules d'une grille à résolution spatiale uniforme. La page Kaggle parle des capitales, mais le CSV contient 268 noms de localités pour 211 noms de pays (286 paires pays–localité) ; certains pays ont donc plusieurs localités dans les données. Après le filtre de couverture, le clustering porte sur 186 pays représentés par 197 séries pays–localité.

Les variables utilisées pour le clustering sont :

| Variable | Description | Unité |
|---|---|---|
| `temperature_celsius` | Température | °C |
| `pressure_mb` | Pression atmosphérique | hPa (équivalent à mb) |
| `precip_mm` | Précipitations quotidiennes rapportées | mm |
| `humidity` | Humidité relative | % |
| `gust_kph` | Rafales de vent | km/h |

Le pays sert à regrouper les observations, mais n'est pas une variable d'entrée de K-Means. Les coordonnées ne servent qu'à positionner les pays sur la carte.

## Démarche et principaux résultats

1. Nous contrôlons les doublons, les données manquantes et les valeurs manifestement impossibles. Les fortes pluies plausibles sont conservées.
2. Nous calculons les moyennes par série « pays–localité » et gardons les séries comportant au moins 365 relevés sur au moins 365 jours.
3. Nous calculons un profil par pays en faisant la moyenne, à poids égal, des profils des localités retenues. Le jeu utilisé comprend 197 séries pays–localité pour 186 pays ; 10 pays ont plusieurs localités retenues.
4. Nous appliquons `log1p` aux précipitations, puis standardisons les cinq variables avec `StandardScaler`.
5. Nous comparons les solutions de K-Means pour $K=2$ à $K=10$, avec l'inertie et le score de silhouette.
6. Nous évaluons la stabilité de K=2 et K=4 sur 100 sous-échantillons contenant chacun 80 % des pays. Le scaler et K-Means sont réajustés à chaque répétition ; les partitions obtenues sont comparées à la solution ajustée sur tous les pays avec l'ARI.

La solution retenue comporte **deux groupes** : elle obtient le meilleur score de silhouette testé (**0,3050**). Le score de quatre groupes est presque identique (0,3048), mais n'apporte pas de séparation nettement meilleure. Les deux groupes rassemblent respectivement 72 et 114 pays. Le notebook présente leurs moyennes dans les unités d'origine.

L'analyse de stabilité donne un ARI médian de **0,978 pour K=2** (Q1–Q3 : 0,957–1,000) et de **0,913 pour K=4** (Q1–Q3 : 0,887–0,944). La solution à deux groupes est donc plus stable au retrait aléatoire de pays dans ce test. L'ARI compare chaque résultat à la partition obtenue sur l'ensemble des données ; il ne s'agit pas d'une validation externe.

Ces groupes donnent une vue d'ensemble des profils météorologiques observés. Ils ne constituent pas une classification climatique officielle.

## Limites d'interprétation

Les données couvrent environ 2,4 ans : cette période ne suffit pas à caractériser le climat à long terme. Les 197 séries retenues représentent 186 pays, mais les localités disponibles ne couvrent pas uniformément chaque territoire. Leur moyenne à poids égal n'est donc ni une moyenne surfacique ni une moyenne pondérée par la population ; elle masque aussi les différences régionales et saisonnières.

K-Means s'appuie sur des distances euclidiennes et privilégie des groupes compacts. La standardisation et la transformation logarithmique des précipitations limitent certains effets d'échelle et d'asymétrie, sans supprimer la sensibilité aux valeurs extrêmes ni les biais de l'agrégation. Le score de silhouette est modéré et presque identique pour K=2 et K=4 (0,3050 et 0,3048) : le choix de deux groupes est donc un compromis simple, pas la preuve qu'il existe deux types naturels de climat. Le sous-échantillonnage teste la sensibilité au retrait aléatoire de pays, mais pas la stabilité sur d'autres périodes, variables ou méthodes.

Le travail de [Joseph Boyard-Micheau, consultable sur HAL](https://theses.hal.science/tel-01124214/document), a nourri notre intérêt pour les précipitations et leur saisonnalité dans un contexte agricole donné. Il ne valide pas à lui seul la sélection des cinq variables pour comparer les pays à l'échelle mondiale.

## Installation et exécution

Téléchargez d'abord `GlobalWeatherRepository.csv` depuis la page Kaggle citée plus haut et placez-le dans `data/GlobalWeatherRepository.csv`. Puis, depuis ce dossier, créez un environnement virtuel et installez les dépendances :

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Sous Windows PowerShell, activez plutôt l'environnement avec :

```powershell
.\.venv\Scripts\Activate.ps1
```

Puis lancez JupyterLab :

```bash
jupyter lab AtelierML_Group3.ipynb
```

Exécutez les cellules dans l'ordre. Le notebook cherche le fichier CSV dans `data/`. S'il n'est pas trouvé et que le notebook est lancé dans Google Colab, il propose de le téléverser.

## Contenu du dossier

```text
atelier-ml-group3/
├── AtelierML_Group3.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Références

- Elgiriyewithana, N. — *World Weather Repository (Daily Updating)*, [Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository/data). [Profil de l'auteur](https://www.kaggle.com/nelgiriyewithana/datasets).
- Joseph Boyard-Micheau, travail consultable sur [HAL](https://theses.hal.science/tel-01124214/document).
- Consignes du projet fournies par l'enseignant (non incluses dans ce dépôt).
