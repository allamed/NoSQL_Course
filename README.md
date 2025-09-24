# 🌍 Mini TP : Premiers pas avec les données géospatiales sur MongoDB Atlas

Dans ce TP, nous allons apprendre à manipuler et visualiser des données géospatiales avec **MongoDB Atlas**.
Nous travaillerons avec la collection **shipwrecks** (épaves de navires), fournie dans les jeux de données d’exemple d’Atlas.

---

## 🎯 Objectifs pédagogiques

* Découvrir MongoDB Atlas et charger un dataset.
* Comprendre la structure de la collection *shipwrecks*.
* Créer un index géospatial pour optimiser les recherches.
* Effectuer des requêtes géospatiales simples.
* Visualiser les résultats directement sur une carte interactive avec Atlas Charts.

---

## 🟢 Étape 1 : Créer un cluster MongoDB Atlas

1. Rendez-vous sur **MongoDB Atlas**.
2. Créez un compte (ou connectez-vous avec Google).
3. Créez un cluster gratuit avec l’option **M0 Sandbox**.

   * Choisissez un fournisseur cloud et une région proche de vous.
4. Attendez quelques minutes que le cluster soit créé.

👉 Ce cluster est une instance MongoDB dans le cloud, prête à être utilisée.

---

## 🟢 Étape 2 : Charger le dataset d’exemple

1. Dans la vue **Clusters**, cliquez sur `… → Load Sample Dataset`.
2. Sélectionnez **sample\_geospatial**.
3. Une fois le chargement terminé, ouvrez **Browse Collections**.

   * Vous trouverez une base **sample\_geospatial** contenant la collection **shipwrecks**.

### 📌 Description des données *shipwrecks*

Chaque document correspond à une épave et contient par exemple :

* `coordinates` : position de l’épave *(longitude, latitude)*.
* `feature_type` : type de structure *(wrecks, rocks, obstruction, etc.)*.
* `depth` : profondeur en mètres.
* `chart`, `history`, etc. : informations supplémentaires.

👉 Le champ principal qui nous intéresse est **coordinates** (géolocalisation).

---

## 🟢 Étape 3 : Créer un index géospatial

Pour exécuter des requêtes géospatiales, MongoDB a besoin d’un index spécial : le type **2dsphere**.

1. Dans la collection **shipwrecks**, allez dans l’onglet *Indexes*.
2. Cliquez sur **Create Index**.
3. Choisissez le champ **coordinates**.
4. Sélectionnez **2dsphere**.
5. Validez.

👉 Cet index permettra à MongoDB d’optimiser les calculs géographiques *(distances, zones, etc.)*.

---

## 🟢 Étape 4 : Requêtes géospatiales avec Charts

Plutôt que de lire des résultats bruts en JSON, nous allons directement visualiser les résultats sur une carte grâce à l’onglet **Charts**.

### 4.1 Ouvrir Charts

1. Dans Atlas, cliquez sur **Charts** (menu de gauche).
2. Créez un **nouveau Dashboard** et ajoutez un **Chart**.
3. Sélectionnez la base **sample\_geospatial** et la collection **shipwrecks**.
4. Choisissez le type de graphique : **Geospatial Scatter (GeoScatter)**.

---

### 4.2 Requête 1 : Afficher toutes les épaves

* Dans **Encodage → Location**, choisissez le champ `coordinates`.
* Chaque point représente une épave sur la carte.

👉 Astuce :

* `Color = feature_type` → les types d’épaves apparaissent avec des couleurs différentes.
* `Size = depth` → plus la profondeur est grande, plus le point est gros.

---

### 4.3 Requête 2 : Filtrer les épaves dans une zone (équivalent de `$geoWithin`)

Ajoutez un **Filter** dans votre Chart :

```json
{
  "coordinates": {
    "$geoWithin": {
      "$geometry": {
        "type": "Polygon",
        "coordinates": [[
          [ -74.0, 40.7 ],
          [ -73.9, 40.7 ],
          [ -73.9, 40.8 ],
          [ -74.0, 40.8 ],
          [ -74.0, 40.7 ]
        ]]
      }
    }
  }
}
```

👉 La carte se mettra à jour pour ne montrer que les épaves dans cette zone.

---

### 4.4 Requête 3 : Trouver les épaves proches d’un point (équivalent `$near`)

Ajoutez un **Filter** dans votre Chart :

```json
{
  "coordinates": {
    "$near": {
      "$geometry": {
        "type": "Point",
        "coordinates": [ -73.93414657, 40.82302903 ]
      },
      "$maxDistance": 5000
    }
  }
}
```

👉 La carte affichera uniquement les épaves situées à moins de **5 km** de ce point.

---

## 🟢 Étape 5 : Expérimenter vos propres visualisations

* Créez un **Bar Chart** pour afficher le nombre d’épaves par `feature_type`.
* Créez une carte interactive en coloriant selon `feature_type` et en variant la taille des points selon `depth`.

👉 Ces exercices permettent de voir la complémentarité entre **requêtes JSON** et **visualisation cartographique**.

---

## 🟢 Conclusion

* Vous avez découvert la collection **shipwrecks**, un dataset géospatial réel.
* Vous avez appris à créer un **index 2dsphere** pour rendre les recherches efficaces.
* Vous avez exécuté des **requêtes géospatiales simples** et les avez visualisées directement sur une carte interactive avec **Atlas Charts**.

✨ MongoDB Atlas combine ainsi **requêtes puissantes** et **visualisation intuitive**, ce qui est idéal pour les applicat
