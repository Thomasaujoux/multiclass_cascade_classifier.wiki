# Relationship between *Skeleton.py* and *Scripts.py*.

This documentation is for anyone who wants to understand how the code is constructed.

## Préambule

Les fonctions du module [*Skeleton.py*](https://al-dev.versailles-grignon.inra.fr/oqali/automatisation-apprentissage/-/blob/master/src/oqlassif/Skeleton.py) prennent en entrée des chaines de caractères contenant le chemin vers les fichiers *csv* qui contiennent les données. Elles s'occupent de les charger, de les convertir en *DataFrame*, puis de les sauvegarder à nouveau dans des fichiers *csv*.

## Preamble

The functions in the [*Skeleton.py*] module take as input strings of characters containing the path to the *csv* files containing the data. They load the data, convert it into *DataFrame*, then save it again in *csv* files.

The functions in the [*Scripts.py*] module take *DataFrame* files as input and return them as output.

The functions in the [*Skeleton.py*] module call the functions in the [*Scripts.py*] module, supplying them with the *DataFrame* they have converted from the *csv* files.

The [commands] call the functions in the [*Skeleton.py*] module.

### _split_

| **Fonctions scripts utilisées** | **Rôle**                    |
|---------------------------------|-----------------------------|
| _check_split_                   | Checking variables          |
| _load_data_                     | Loading Data                |
| _split_train_test_              | Partitioning data           |
| _save_data_                     | Data backup                 |

### _train_

| **Fonctions scripts utilisées** | **Rôle**                                    | **Note**                                                                                                                         |
|---------------------------------|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| _check_train_                   | Vérification des variables                  |                                                                                                                                  |
| _load_data_                     | Chargement des données                      |                                                                                                                                  |
| _check_classifiers_train_       | Vérification des classifieurs               | Si un fichier _yaml_ d'hyperparamètres pour les classifieurs famille est fourni, vérifie si tous les secteurs y sont renseignés. |
| _prepare_data_                  | Préparation des données                     | Prétraitement et vectorisation                                                    |
| _select_hyperparameters_        | Sélection et/ou lecture des hyperparamètres | Lecture si fichier _yaml_ renseigné, sélection sinon.                                                                            |
| _save_hyperparameters_          | Sauvegarde des hyperparamètres sélectionnés | Dans deux fichiers _yaml_.                                                                                                       |
| _train_data_                    | Entraînement des classifieurs               |                                                                                                                                  |
| _save_classifiers_              | Sauvegarde des classifieurs                 | Fichiers _joblib_                                                                                                                |

### _test_

| **Fonctions scripts utilisées** | **Rôle**                         | **Note**                                                                           |
|---------------------------------|----------------------------------|------------------------------------------------------------------------------------|
| _check_test_                    | Vérification des variables       |                                                                                    |
| _load_data_                     | Chargement des données           | Fichier _csv_.                                                                     |
| _prepare_data_                  | Préparation des données          | Prétraitement et vectorisation                                                     |
| _check_classifiers_test_        | Vérification des classifieurs    | Vérifie que les secteurs et familles du jeu de test puissent être toutes prédites. |
| _test_data_                     | Prédiction des secteurs/familles |                                                                                    |
| _test_metrics_                  | Génération de métriques          | Accuracy, rapports de classification, matrices de confusion...                     |
| _save_data_                     | Sauvegarde des données           | Fichier _csv_.                                                                     |

### _predict_

| **Fonctions scripts utilisées** | **Rôle**                         | **Note**                                                             |
|---------------------------------|----------------------------------|----------------------------------------------------------------------|
| _check_predict_                 | Vérification des variables       |                                                                      |
| _load_data_                     | Chargement des données           | Fichier _csv_.                                                       |
| _prepare_data_                  | Préparation des données          | Prétraitement et vectorisation                                       |
| _predict_data_                  | Prédiction des secteurs/familles |                                                                      |
| _add_flags_                     | Ajout d'un drapeau               | "A vérifier" si les probabilités sont en dessous d'un certain seuil. |
| _save_data_                     | Sauvegarde des données           | Fichier _csv_.                                                       |