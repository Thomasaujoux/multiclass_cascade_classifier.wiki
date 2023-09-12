# Package architecture

## Architecture

    ├── LICENSE
    ├── README.md
    ├── dist/ <- Folder containing the package
    ├── examples/ <- For testing
    │   ├── data/
    │   │   └── merged_final.csv
    │   ├── log/
    │   ├── metrics/
    │   │   ├── classification_report_famille.xlsx
    │   │   ├── classification_report_secteur.xlsx
    │   │   ├── confusion_matrix_famille.xlsx
    │   │   ├── confusion_matrix_secteur.xlsx
    │   │   ├── general_stats.txt
    │   │   └── predictions.csv
    │   ├── models/
    │   │   ├── hyper-family.yaml
    │   │   ├── hyper-sector.yaml
    │   │   └── secteurs.joblib
    │   ├── predict_out/
    │   │   └── predictions.csv
    │   └── train_test/
    │       ├── test_split.csv
    │       └── train_split.csv
    ├── pyproject.toml <- To generate the package
    ├── setup.cfg <- To generate the package
    └── src/ <- Package source code
        ├── multiclass_cascade_classifier/
        │   ├── Scripts.py
        │   ├── Skeleton.py
        │   ├── __init__.py
        │   ├── base/
        │   │   ├── ClassifierHelper.py
        │   │   ├── DataFrameNormalizer.py
        │   │   ├── DataHelper.py
        │   │   ├── DataPredicter.py
        │   │   ├── DataTrainer.py
        │   │   ├── DataVectorizer.py
        │   │   ├── FeaturesManipulator.py
        │   │   ├── HyperSelector.py
        │   │   ├── LogJournal.py
        │   │   ├── MetricsGenerator.py
        │   │   ├── PreProcessing.py
        │   │   ├── VariablesChecker.py
        │   │   ├── __init__.py
        │   │   └── variables/ <- Contains general variables
        │   │       ├── Variables.py
        │   │       ├── __init__.py
        │   ├── predict.py
        │   ├── split.py
        │   ├── test.py
        │   └── train.py
        └── multiclass_cascade_classifier.egg-info/

## Source code

### Variables.py

This file contains all the variables used in the code: 

- Database fields : *product_id*, *family_id*, *sector_id*, *sales_name*...
- Output DataFrame fields : *prediction*, *proba*, etc.
- etc.

### Skeleton.py

This module contains the *skeleton* functions. They take the same arguments as the commands and are responsible for : 

- Load the data
- Call the corresponding script functions
- Saving the data

### Scripts.py

This module contains the functions that run the process for each command. They receive and return DataFrames.


### Other modules

The other modules contain the functions called by Scripts.py. The functions have been grouped by purpose.

| Module                     | Target                                                   |
| -------------------------- | -------------------------------------------------------- |
| ClassifierHelper.py        | Loading and saving classifiers                           |
| PreProcessing.py           | Data standardisation                                     |
| DataFrameNormalizer.py     | Preprocessing the data set                               |
| DataHelper.py              | Loading & saving data                                    |
| DataTrainer.py             | Data training                                            |
| DataPredicter.py           | Prediction of sectors and families                       |
| DataVectorizer.py          | Vectorisation of the data set                            |
| HyperSelector.py           | Loading, selecting and saving hyperparameters            |
| LogJournal.py              | Writing and saving logs                                  |
| FeaturesManipulator.py     | Manipulation of DataFrames                               |
| MetricsGenerator.py        | Generation of metrics/statistics                         |
| VariablesChecker.py        | Verification of arguments given by the user              |


## Test folder

This folder contains examples of use.