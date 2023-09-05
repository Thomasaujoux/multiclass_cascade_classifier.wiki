# Package architecture

## Architecture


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

| Module                     | Métier                                                   |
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