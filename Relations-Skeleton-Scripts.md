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

| **Script functions used**       | **Goal**                    |
|---------------------------------|-----------------------------|
| _check_split_                   | Checking variables          |
| _load_data_                     | Loading Data                |
| _split_train_test_              | Partitioning data           |
| _save_data_                     | Data backup                 |

### _train_

| **Fonctions scripts utilisées** | **Rôle**                                    | **Note**                                                                                                                         |
|---------------------------------|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| _check_train_                   | Checking variables                          |                                                                                                                                  |
| _load_data_                     | Loading data                                |  
| _prepro_                        | Formalising data                            |                                                                                             
| _check_classifiers_train_       | Verification of classifiers                 | If a _yaml_ file of hyperparameters for family classifiers is supplied, check that all the sectors are filled in. |
| _prepare_data_                  | Data preparation                            | Pre-processing and vectorisation.                                                    |
| _select_hyperparameters_        | Select and/or read hyperparameters          | Read if _yaml_ file is filled in, otherwise select.                                                                          |
| _save_hyperparameters_          | Saving selected hyperparameters             | In two _yaml_ files.                                                                                                     |
| _train_data_                    | Training classifiers                        |                                                                                                                                  |
| _save_classifiers_              | Saving the classifiers                      | _joblib_ files                                                                                                                 |

### _test_

| **Script functions used** | **Role** | **Note** |
|---------------------------------|----------------------------------|------------------------------------------------------------------------------------|
| _check_test_ | Checking variables | |
| _load_data_ | Loading Data | File _csv_.                                                                     |
| _prepare_data_  | Prepare data | Preprocessing and vectorisation
| _check_classifiers_test_ | Verification of classifiers | Verifies that the sectors and families in the test set can all be predicted. |
| _test_data_ | Prediction of sectors/families |
| _test_metrics_ | Generation of metrics                     |Accuracy, classification ratios, confusion matrices...
| _save_data_ | Save data | File _csv_.                                                                     |

### _predict_

| **Fonctions scripts utilisées** | **Rôle**                         | **Note**                                                             |
|---------------------------------|----------------------------------|----------------------------------------------------------------------|
| _check_predict_                 | Vérification des variables       |                                                                      |
| _load_data_                     | Chargement des données           | Fichier _csv_.                                                       |
| _prepare_data_                  | Préparation des données          | Prétraitement et vectorisation                                       |
| _predict_data_                  | Prédiction des secteurs/familles |                                                                      |
| _add_flags_                     | Ajout d'un drapeau               | "A vérifier" si les probabilités sont en dessous d'un certain seuil. |
| _save_data_                     | Sauvegarde des données           | Fichier _csv_.                                                       |


| **Script functions used** | **Role** | **Note** |
|---------------------------------|----------------------------------|----------------------------------------------------------------------|
| _check_predict_ | Checking variables | |
| Load_data_ | File _csv_.                                                       |
| Prepare_data_ | Preprocessing and vectorisation |
| _predict_data_ | Prediction of sectors/families |
| _add_flags_ | Add a "To be checked" flag if probabilities are below a certain threshold. |
| _save_data_ | Save data | File _csv_.                                                       |