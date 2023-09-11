# Relationship between *Skeleton.py* and *Scripts.py*.

This documentation is for anyone who wants to understand how the code is constructed.

## Preamble

The functions in the *Skeleton.py* module take as input strings of characters containing the path to the *csv* files containing the data. They load the data, convert it into *DataFrame*, then save it again in *csv* files.

The functions in the *Scripts.py* module take *DataFrame* files as input and return them as output.

The functions in the *Skeleton.py* module call the functions in the *Scripts.py* module, supplying them with the *DataFrame* they have converted from the *csv* files.

The commands call the functions in the *Skeleton.py* module.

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
| _check_predict_                 | Checking variables       |                                                                      |
| _load_data_                     | Loading data           | File _csv_.                                                      |
| _prepare_data_                  | Data preparation          | Pre-processing and vectorisation                                       |
| _predict_data_                  | Sector/family prediction |                                                                      |
| _add_flags_                     | Adding a flag               | "A vérifier" if the probabilities are below a certain threshold.  |
| _save_data_                     | Data backup           | File _csv_.                                                       |
