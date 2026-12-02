# Schéma des données de l'interface TrendLab

Format attendu par l'interface combinée (`web/src/donnees/fictives.ts`). Livrer les résultats dans ce format, en JSON, permet de les brancher sans toucher aux écrans. Les noms de champs sont ceux du code : à garder tels quels.

Ne pas fournir : les couleurs, les emblèmes, l'emplacement sur le rayon et la liste des labos. Le front s'en charge.

## 1. Tendance

| Champ       | Type    |        Description                        |
| ----------- | ------  | ------------------------------------------|
| `id`        | string  |   identifiant                             |
| `nom`       | string  |   nom de la tendance                      |
| `verdict`   | string  |  `durable`, `a-confirmer`, `buzz`         |
| `score`     | int     |   score de 0 à 100                        |


## 2. Produit (grande partie par IA)

| Champ             | Type                   | Description                                                   |
| ----------------- | ---------------------- | --------------------------------------------- | ------------------------------------------------------------- |
| `id`              | string                  | identifiant du produit                                        |
| `nom`             | string                  | nom affiché                                                   |
| `labo`            | string                  | segment Givaudan du produit                                   |
| `sousCategorie`   | string                  | un des thèmes du segment (section 6)          | type de produit                                               |
| `tendances`       | list          |tendances qui portent le produit                              |
| `aromes`          | list         |  arômes de la formule                                          |
| `ingredients`     | list        |   ingrédients principaux                                        |
| `differenciation` | string      | ce qui distingue le produit (rédigé par une IA, à signaler)    |
| `concurrence`     | list  | lancements proches                                            |
| `criteres`        | list     |notes des 4 critères ; le score d'opportunité en est calculé |
| `elan`            | int                 | forme récente de la courbe                                    |
| `delai`           | string                 |  délai estimé de mise sur le marché                            |
| `preuves`         | list       | éléments sourcés                                              |
| `actions`         | list       |  recommandations (rédigées par une IA, à signaler)              |
| `courbe`          | objet                  | intérêt mesuré et prévu ( impossible à faire par l'IA)                                |


## 3. Arôme

| Champ       | Type    | Valeurs                  | Description                                          |
| ----------- | ------- | ------------------------ | ---------------------------------------------------- |
| `id`      | texte   | par exemple `AR-YUZ-0087` | code de l'arôme                                      |
| `nom`       | string   |                          | nom affiché                                          |
| `catalogue` | boolean | `true` ou `false`        | `true` : déjà au catalogue ; `false` : à développer  |

## 4. Concurrent

| Champ     | Type  | Description                                                        |
| --------- | ----- | ------------------------------------------------------------------ |
| `qui`     | string | type d'acteur, sans nom de marque (par exemple « Une marque de sodas bio ») |
| `produit` | string | produit lancé                                                      |
| `quand`   | string | par exemple `il y a 7 mois`                                        |

## 5. Signal

| Champ       | Type   | Valeurs                                              | Description             |
| ----------- | ------ | ---------------------------------------------------- | ----------------------- |
| `id`     | string  | une phrase                                           | ce que dit la preuve    |
| `source`    | string  | `GDELT`, `Google Trends`, `Presse` | source ouverte          |
| `date`      | datetime  | `AAAA-MM-JJ`                                         | date du signal          |
| `tendance` | int | de 0 à 100                                           | fiabilité, en %         |
| `verdict`    | string  | `Retenu`, `À confirmer`                              | statut de la preuve     |

## 6. Segments et thèmes (valeurs fixées par le front)

| `labo`             | Thèmes possibles pour `sousCategorie`                                                                                                                 |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `labo-boissons`    | Jus prêts à boire, Boissons gazeuses, Eaux en bouteille, Thés et infusions de plantes, Boissons alcoolisées, Boissons peu ou pas alcoolisées, Boissons santé |
| `labo-laitiers`    | Boissons lactées, Yaourts, Glaces, Desserts frais et instantanés, Fromages frais à tartiner, Pâtes à tartiner                                          |
| `labo-sucre`       | Biscuits et crackers, Céréales, Gâteaux, Desserts, Chocolat, Confiserie                                                                               |
| `labo-sale`        | Soupes et bouillons, Plats préparés, Sauces et dips, Plats de nouilles, Charcuteries et viandes transformées, Alternatives végétales                   |
| `labo-snacks`      | Chips et nachos, Fruits à coque, Snacks cuits au four ou soufflés, Snacks « meilleurs pour la santé »                                                  |
| `labo-complements` | Digestion et immunité, Esprit et énergie, Santé intime, Santé physique                                                                                |
| `labo-animal`      | Aliments pour chiens, Aliments pour chats                                                                                                            |

## 7. Critères du score

Quatre critères, dans cet ordre. Les poids sont à confirmer par la Data (ticket #89) ; leur somme vaut 1.

| Ordre | Critère                 | Poids actuel | Ce qu'il mesure                                         |
| ----- | ----------------------- | ------------ | ------------------------------------------------------- |
| 1     | Dynamique des signaux   | 0,30         | les signaux montent-ils, et à quelle vitesse            |
| 2     | Diversité des sources   | 0,20         | combien de familles de sources et de pays en parlent    |
| 3     | Crédibilité des signaux | 0,25         | la part des signaux fiables et récents                  |
| 4     | Potentiel Givaudan      | 0,25         | la proximité avec les arômes et savoir-faire maîtrisés  |

## 8. Courbe d'un produit

| Champ    | Type               | Valeurs        | Description                                   |
| -------- | ------------------ | -------------- | --------------------------------------------- |
| `mesure` | liste de 12 nombres | de 0 à 100     | intérêt des 12 derniers mois, du plus ancien au mois actuel |
| `prevu`  | liste de 6 nombres  | de 0 à 100     | prévision des 6 mois suivants                 |
| `marge`  | liste de 6 nombres  | de 0 à 100     | marge d'incertitude de chaque mois prévu      |

## 9. Chiffres du traitement (affichés dans l'usine)

| Champ            | Type   | Description                                                  |
| ---------------- | ------ | ------------------------------------------------------------ |
| `signauxParJour` | nombre | signaux récoltés par jour                                    |
| `signauxRanges`  | nombre | signaux restant après regroupement                           |
| `signauxGardes`  | nombre | signaux gardés après le tri                                  |
| `motifsEcart`    | liste  | pour chaque motif (`Doublons`, `Hors sujet`, `Source non vérifiable`, `Publicité déguisée`) : `motif` et `nombre` |
| `volumeParSource`| liste  | pour chaque source de la section 5 : `source` et `volumeJour`  |


## 1. Métadonnées de la livraison

| Champ        | Type  | Description                                              |
| ------------ | ----- | -------------------------------------------------------- |
| `genereLe`   | texte | date de génération, `AAAA-MM-JJ`                         |
| `modeleIA`   | texte | modèle utilisé pour les textes (`actions`, `differenciation`) |
| `donnees`    | texte | `reelles`, `simulees` ou `mixtes`, pour l'affichage à l'écran |

## Exemple minimal en JSON

```json
{
  "genereLe": "2026-12-02",
  "modeleIA": "nom-du-modele",
  "donnees": "mixtes",
  "tendances": [
    { "id": "yuzu", "nom": "Yuzu", "verdict": "durable", "confiance": 0.78, "phase": "croissance" }
  ],
  "produits": [
    {
      "id": "limonade-yuzu",
      "nom": "Limonade au yuzu",
      "labo": "labo-boissons",
      "sousCategorie": "Boissons gazeuses",
      "tendances": ["yuzu"],
      "aromes": [{ "code": "AR-YUZ-0087", "nom": "Zeste de yuzu", "catalogue": true }],
      "ingredients": ["Jus de yuzu", "Eau gazeuse"],
      "differenciation": "Une phrase.",
      "concurrence": [{ "qui": "Une marque de sodas bio", "produit": "Limonade citron-gingembre", "quand": "il y a 7 mois" }],
      "criteres": [82, 74, 80, 76],
      "elan": 0.6,
      "delai": "1 à 2 mois",
      "preuves": [
        { "titre": "Une phrase.", "source": "Google Trends", "date": "2026-11-09", "fiabilite": 81, "statut": "Retenu" }
      ],
      "actions": ["Une action courte."],
      "courbe": {
        "mesure": [40, 42, 45, 44, 48, 50, 53, 55, 58, 60, 63, 66],
        "prevu": [68, 70, 71, 73, 74, 75],
        "marge": [5, 7, 9, 11, 13, 15]
      }
    }
  ],
  "poidsCriteres": [0.3, 0.2, 0.25, 0.25],
  "traitement": {
    "signauxParJour": 12400,
    "signauxRanges": 3100,
    "signauxGardes": 640,
    "motifsEcart": [{ "motif": "Doublons", "nombre": 1320 }],
    "volumeParSource": [{ "source": "GDELT", "volumeJour": 6400 }]
  },
  "rejeu": { "titre": "Une phrase.", "texte": "Deux ou trois phrases.", "source": "Source et date." }
}
```
